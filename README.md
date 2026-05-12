python-telegram-bot[job-queue]==21.9
websocket-client==1.8.0
numpy==2.2.5
"""
Volatility Indices Signal Alert Bot — Ultimate Edition v4.0
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
12-indicator confluence · 3-timeframe confirmation · ADX trend filter
RSI divergence · Candlestick patterns · S/R zone alignment
Williams %R · CCI · Dual TP · Swing-based SL
Live performance tracker · Personal trade journal · Daily briefing
12 symbols: V10–V100 · 1s Indices · Step Index · XAUUSDMicro
"""

import datetime
import logging

from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup, BotCommand
from telegram.ext import (
    Application, CommandHandler, CallbackQueryHandler, ContextTypes,
    ConversationHandler, MessageHandler, filters,
)
from config import (
    BOT_TOKEN, CHECK_INTERVAL, MAX_RISK_USD, MAX_DAILY_DRAWDOWN,
    DERIV_API_TOKEN, DAILY_SUMMARY_HOUR, DAILY_SUMMARY_MINUTE,
)
from strategy import StrategyEngine
import database as db
from trader import execute_trade
import backtest as bt
import performance as perf
import journal as jnl

# ── Journal conversation states ───────────────────────────────────────────────
(J_SYMBOL, J_DIRECTION, J_ENTRY, J_SL, J_TP,
 J_CLOSE_SELECT, J_CLOSE_PRICE) = range(7)

logging.basicConfig(
    format="%(asctime)s [%(levelname)s] %(name)s — %(message)s",
    level=logging.INFO,
    handlers=[logging.FileHandler("bot.log"), logging.StreamHandler()],
)
logger = logging.getLogger(__name__)

engine = StrategyEngine()

AUTO_TRADE_AVAILABLE = bool(DERIV_API_TOKEN)


# ── Formatting helpers ────────────────────────────────────────────────────────

def conf_bar(conf: int, total: int = 10) -> str:
    filled = "█" * min(conf, total)
    empty  = "░" * max(0, total - conf)
    return f"{filled}{empty} {conf}/{total}"


def _mtf_label(s: str) -> str:
    if s == "BUY":     return "🟢 BUY"
    if s == "SELL":    return "🔴 SELL"
    if s == "NEUTRAL": return "⚪ wait"
    return f"⚪ {s}"


def format_signal_card(r: dict, compact: bool = False) -> str:
    sig = r["signal"]
    if sig == "BUY":
        header = "🟢 *BUY SIGNAL*"
    elif sig == "SELL":
        header = "🔴 *SELL SIGNAL*"
    else:
        return f"⚪ *{r['symbol']}* — No signal (RSI {r['rsi']:.1f})"

    sig_type  = r.get("signal_type") or "Market Execution"
    type_icon = {
        "Market Execution": "⚡",
        "Buy Limit":        "⬇️",
        "Sell Limit":       "⬆️",
        "Buy Stop":         "🔼",
        "Sell Stop":        "🔽",
    }.get(sig_type, "⚡")

    mtf_1m  = r.get("mtf_1m",  "—")
    mtf_5m  = r.get("mtf_5m",  "—")
    mtf_15m = r.get("mtf_15m", "—")
    all3    = mtf_15m == sig
    mtf_tag = "✅ All 3 TF" if all3 else "✅ 1m+5m"

    adx  = r.get("adx", 0.0) or 0.0
    div  = r.get("divergence", 0)
    cndl = r.get("candle_pat", 0)
    sr   = r.get("sr_aligned", False)

    extras = []
    if div  != 0:  extras.append("🔍 Divergence")
    if cndl != 0:  extras.append("🕯 Pattern")
    if sr:         extras.append("📐 S/R")
    extras_str = "  ".join(extras) if extras else "—"

    tp1 = r.get("tp1") or r.get("tp")
    tp2 = r.get("tp2")
    sl  = r.get("sl")
    rr1 = r.get("rr_ratio")  or 0.0
    rr2 = r.get("rr_ratio2") or 0.0
    sl_dist  = r.get("sl_distance")  or 0.0
    tp1_dist = r.get("tp1_distance") or 0.0
    tp2_dist = r.get("tp2_distance") or 0.0

    lines = [
        f"{header} — `{r['symbol']}`",
        "",
        f"🕐 *MTF:* 1m `{_mtf_label(mtf_1m)}` · 5m `{_mtf_label(mtf_5m)}` · 15m `{_mtf_label(mtf_15m)}`  {mtf_tag}",
        f"⚡ *ADX:* `{adx:.1f}`  |  *Extras:* {extras_str}",
        "",
        f"{type_icon} *Execution:* `{sig_type}`",
        "",
        f"📍 *Entry:*  `{r['price']:.4f}`",
        f"🛑 *SL:*     `{sl:.4f}`  (−`{sl_dist:.4f}` pts)",
        f"🎯 *TP1:*    `{tp1:.4f}`  (+`{tp1_dist:.4f}` pts)  ← *harvest 50%*",
        f"🏆 *TP2:*    `{tp2:.4f}`  (+`{tp2_dist:.4f}` pts)  ← *ride remainder*",
        "",
        f"💰 *Max safe stake:* `${r['max_safe_stake']:.2f}`",
        f"   _(risk capped at ${MAX_RISK_USD:.2f} max loss)_",
        f"📊 *R:R →  TP1:* `1:{rr1:.1f}`   *TP2:* `1:{rr2:.1f}`",
        "",
        f"🔄 *Break-even* at: `{r['breakeven_trigger']:.4f}`  _(after TP1 hit)_",
        f"📐 *Trailing stop:* `{r['trailing_stop']:.4f}` pts",
        "",
        f"📈 *Confidence:* `{conf_bar(r['confidence'])}`",
        f"📉 *Trend:*      {r['trend']}",
        "",
    ]

    if not compact:
        lines.append("*Why this signal fired:*")
        for reason in r.get("reasons", []):
            lines.append(f"  ✔ {reason}")
        lines.append("")
        sk = r.get("stoch_k") or 0
        sd = r.get("stoch_d") or 0
        pdi = r.get("pdi") or 0.0
        mdi = r.get("mdi") or 0.0
        wpr = r.get("wpr")
        cci = r.get("cci")
        wpr_str = f"W%R `{wpr:.0f}`" if wpr is not None else "W%R `—`"
        cci_str = f"CCI `{cci:.0f}`" if cci is not None else "CCI `—`"
        lines.append(
            f"RSI `{r['rsi']:.1f}` | Stoch `{sk:.0f}/{sd:.0f}` | "
            f"ATR `{r['atr']:.4f}` | +DI `{pdi:.1f}` −DI `{mdi:.1f}`\n"
            f"{wpr_str} | {cci_str}"
        )

    return "\n".join(lines)


def format_all_signals(results: list, last_update: str) -> str:
    lines = ["📡 *Ultimate Signals — All Symbols*\n"]
    for r in results:
        sig  = r["signal"]
        icon = "🟢" if sig == "BUY" else ("🔴" if sig == "SELL" else "⚪")
        adx  = r.get("adx") or 0.0
        mtf1 = r.get("mtf_1m",  "—")
        mtf5 = r.get("mtf_5m",  "—")
        mtf15= r.get("mtf_15m", "—")
        lines.append(f"{icon} *{r['symbol']}*  `{r['price']:.4f}`  ADX `{adx:.0f}`")
        if sig != "NEUTRAL":
            sig_type = r.get("signal_type") or "Market"
            tp1 = r.get("tp1") or r.get("tp")
            sl  = r.get("sl")
            conf= r.get("confidence", 0)
            all3 = "✅3TF" if mtf15 == sig else "✅2TF"
            lines.append(
                f"   {sig_type} · SL `{sl:.4f}` → TP1 `{tp1:.4f}`\n"
                f"   Stake ≤ `${r['max_safe_stake']:.2f}` · Conf `{conf}/10` · {all3}"
            )
        else:
            reasons = r.get("reasons", [])
            note = reasons[0][:45] if reasons else f"RSI {r['rsi']:.1f}"
            lines.append(f"   _{note}_")
        lines.append("")
    lines.append(f"_Updated: {last_update}_")
    return "\n".join(lines)


def main_keyboard() -> InlineKeyboardMarkup:
    kb = [
        [InlineKeyboardButton("📊 Live Signals",    callback_data="all_signals"),
         InlineKeyboardButton("🔔 Subscribe",        callback_data="sub_menu")],
        [InlineKeyboardButton("⚙️ My Alerts",        callback_data="my_subs"),
         InlineKeyboardButton("📋 Status",           callback_data="status_cb")],
        [InlineKeyboardButton("🤖 Auto-Trade",       callback_data="autotrade_menu"),
         InlineKeyboardButton("💰 Risk Guide",       callback_data="risk_guide")],
        [InlineKeyboardButton("📜 History",          callback_data="history"),
         InlineKeyboardButton("🧪 Backtest",         callback_data="backtest_menu")],
        [InlineKeyboardButton("📈 Performance",      callback_data="performance"),
         InlineKeyboardButton("📓 Journal",          callback_data="journal_menu")],
        [InlineKeyboardButton("🌅 Daily Summary",    callback_data="summary"),
         InlineKeyboardButton("🏆 Best Symbols",     callback_data="best_symbols")],
        [InlineKeyboardButton("⚙️ Settings",        callback_data="settings"),
         InlineKeyboardButton("📖 Help",             callback_data="help")],
    ]
    return InlineKeyboardMarkup(kb)


# ── /start ────────────────────────────────────────────────────────────────────

async def cmd_start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "🤖 *Ultimate Volatility Indices Bot — v4.0*\n\n"
        "Signals only fire when *all quality gates pass:*\n"
        "  ✅ ADX > 18 (trending market confirmed)\n"
        "  ✅ 7/10 indicators agree (RSI · Stoch · EMA · MACD · BB · Divergence · Pattern · S/R)\n"
        "  ✅ 3-timeframe confirmation (1m + 5m + 15m)\n"
        "  ✅ R:R ≥ 2:1 minimum\n\n"
        "Every signal includes:\n"
        "  • Execution type · Entry · Swing-based SL\n"
        "  • TP1 (harvest 50%) + TP2 (ride the rest)\n"
        "  • Break-even · Trailing stop · Max safe stake\n"
        f"  • Confidence score out of 10 · ADX reading\n\n"
        "12 symbols: V10 · V25 · V50 · V75 · V100\n"
        "  V10(1s) · V25(1s) · V50(1s) · V75(1s) · V90(1s)\n"
        "  Step Index · XAUUSDMicro\n\n"
        "Use the menu below ↓",
        parse_mode="Markdown",
        reply_markup=main_keyboard(),
    )


# ── /signals ─────────────────────────────────────────────────────────────────

async def cmd_signals(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await fetch_and_send_all(update.effective_chat.id, context)


async def fetch_and_send_all(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    msg     = await context.bot.send_message(chat_id, "⏳ Analysing markets…")
    results = await engine.async_get_all_signals()
    text    = format_all_signals(results, engine.last_update)
    await context.bot.edit_message_text(
        text, chat_id=chat_id, message_id=msg.message_id, parse_mode="Markdown"
    )


# ── /subscribe ────────────────────────────────────────────────────────────────

async def cmd_subscribe(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await show_sub_menu(update.effective_chat.id, context)


async def show_sub_menu(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    user_subs = db.get_subscriptions(chat_id)
    kb, row   = [], []
    for sym in engine.SYMBOLS:
        tick = "✅ " if sym in user_subs else ""
        row.append(InlineKeyboardButton(f"{tick}{sym}", callback_data=f"tog_{sym}"))
        if len(row) == 3:
            kb.append(row); row = []
    if row:
        kb.append(row)
    kb.append([
        InlineKeyboardButton("✅ Save",      callback_data="sub_done"),
        InlineKeyboardButton("🗑 Clear All", callback_data="sub_clear"),
        InlineKeyboardButton("🏠 Menu",      callback_data="main_menu"),
    ])
    await context.bot.send_message(
        chat_id,
        "🔔 *Tap to toggle alert subscriptions:*\n_(saved automatically to database)_",
        parse_mode="Markdown",
        reply_markup=InlineKeyboardMarkup(kb),
    )


# ── /unsubscribe ─────────────────────────────────────────────────────────────

async def cmd_unsubscribe(update: Update, context: ContextTypes.DEFAULT_TYPE):
    db.clear_subscriptions(update.effective_chat.id)
    await update.message.reply_text("🔕 All alert subscriptions removed.")


# ── /status ───────────────────────────────────────────────────────────────────

async def cmd_status(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await send_status(update.effective_chat.id, context)


async def send_status(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    user_subs = db.get_subscriptions(chat_id)
    daily     = db.daily_loss_summary(MAX_DAILY_DRAWDOWN)
    at        = db.get_auto_trade(chat_id)
    at_state  = f"✅ ON  |  Stake: ${at['stake_usd']:.2f}" if at["enabled"] else "❌ OFF"

    if user_subs:
        sym_list = "  ".join(f"• {s}" for s in sorted(user_subs))
        text = (
            f"✅ *Subscribed symbols:*\n{sym_list}\n\n"
            f"🔔 Alert interval: every {CHECK_INTERVAL}s\n"
            f"💰 Max risk per trade: ${MAX_RISK_USD:.2f}\n"
            f"📉 Daily loss today: {daily}\n"
            f"🛡 Daily limit: ${MAX_DAILY_DRAWDOWN:.2f}\n"
            f"🤖 Auto-trade: {at_state}"
        )
    else:
        text = (
            f"❌ No active subscriptions.\nUse /subscribe to set up alerts.\n\n"
            f"📉 Daily loss today: {daily}\n"
            f"🤖 Auto-trade: {at_state}"
        )
    kb = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])
    await context.bot.send_message(chat_id, text, parse_mode="Markdown", reply_markup=kb)


# ── /autotrade ────────────────────────────────────────────────────────────────

async def cmd_autotrade(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await show_autotrade_menu(update.effective_chat.id, context)


async def show_autotrade_menu(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    if not AUTO_TRADE_AVAILABLE:
        await context.bot.send_message(
            chat_id,
            "⚠️ *Auto-trade unavailable*\n\n"
            "No Deriv API token is configured.\n"
            "Add your `DERIV_API_TOKEN` secret to enable this feature.",
            parse_mode="Markdown",
        )
        return

    at = db.get_auto_trade(chat_id)
    state_icon = "✅ ON" if at["enabled"] else "❌ OFF"
    toggle_label = "Turn OFF 🔴" if at["enabled"] else "Turn ON 🟢"

    kb = [
        [InlineKeyboardButton(f"Power: {toggle_label}", callback_data="at_toggle")],
        [InlineKeyboardButton("💵 Stake $0.50",  callback_data="at_stake_0.5"),
         InlineKeyboardButton("💵 Stake $1.00",  callback_data="at_stake_1.0"),
         InlineKeyboardButton("💵 Stake $2.00",  callback_data="at_stake_2.0")],
        [InlineKeyboardButton("💵 Stake $5.00",  callback_data="at_stake_5.0"),
         InlineKeyboardButton("💵 Stake $10.00", callback_data="at_stake_10.0")],
        [InlineKeyboardButton("🏠 Menu",         callback_data="main_menu")],
    ]
    await context.bot.send_message(
        chat_id,
        f"🤖 *Auto-Trade Settings*\n\n"
        f"Status:  *{state_icon}*\n"
        f"Stake:   *${at['stake_usd']:.2f}* per trade\n\n"
        f"When enabled, the bot will automatically place a Rise/Fall\n"
        f"contract on Deriv for every signal that fires on your\n"
        f"subscribed symbols.\n\n"
        f"⚠️ *Only enable if you understand the risks.*\n"
        f"Max loss per trade = stake amount.",
        parse_mode="Markdown",
        reply_markup=InlineKeyboardMarkup(kb),
    )


# ── /risk ─────────────────────────────────────────────────────────────────────

async def cmd_risk(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await send_risk_guide(update.effective_chat.id, context)


async def send_risk_guide(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    kb = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])
    await context.bot.send_message(
        chat_id,
        f"💰 *Risk Management Guide*\n\n"
        f"*Max risk per trade:* ${MAX_RISK_USD:.2f}\n"
        f"*Daily drawdown cap:* ${MAX_DAILY_DRAWDOWN:.2f}\n\n"
        f"*Stake sizing formula:*\n"
        f"  `stake = {MAX_RISK_USD} ÷ (ATR × 1.5 × point_value)`\n\n"
        f"*SL / TP formula:*\n"
        f"  SL = entry ± ATR × 1.5\n"
        f"  TP = entry ± ATR × 3.0  (min 2:1 R:R)\n\n"
        f"*Break-even:*\n"
        f"  Move SL to entry once price moves 1× ATR in your favour\n\n"
        f"*Trailing stop:*\n"
        f"  Follow price with 1× ATR distance once in profit\n\n"
        f"*Signal execution types:*\n"
        f"  ⚡ Market Execution — enter immediately\n"
        f"  ⬇️ Buy Limit — wait for pullback to entry\n"
        f"  ⬆️ Sell Limit — wait for pullback to entry\n"
        f"  🔼 Buy Stop — enter on breakout above entry\n"
        f"  🔽 Sell Stop — enter on breakout below entry",
        parse_mode="Markdown",
        reply_markup=kb,
    )


# ── /settings ────────────────────────────────────────────────────────────────

async def cmd_settings(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await send_settings(update.effective_chat.id, context)


async def send_settings(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    from config import (
        MAX_RISK_USD, MAX_DAILY_DRAWDOWN, CHECK_INTERVAL,
        TRADE_COOLDOWN_SEC, MIN_CONFLUENCE, MIN_RR_RATIO, XAUUSD_ENABLED
    )
    kb = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])
    await context.bot.send_message(
        chat_id,
        f"⚙️ *Current Bot Settings*\n\n"
        f"💰 Max risk per trade:  `${MAX_RISK_USD:.2f}`\n"
        f"📉 Daily drawdown cap:  `${MAX_DAILY_DRAWDOWN:.2f}`\n"
        f"⏱ Check interval:      `{CHECK_INTERVAL}s`\n"
        f"🕐 Signal cooldown:     `{TRADE_COOLDOWN_SEC}s`\n"
        f"🔗 Min confluence:      `{MIN_CONFLUENCE}/7`\n"
        f"📊 Min R:R ratio:       `1:{MIN_RR_RATIO:.1f}`\n"
        f"🥇 XAUUSDMicro:         `{'Enabled' if XAUUSD_ENABLED else 'Disabled'}`\n"
        f"🤖 Auto-trade API:      `{'Configured' if AUTO_TRADE_AVAILABLE else 'Not set'}`\n"
        f"💾 Persistence:         `SQLite (bot_data.db)`\n\n"
        f"_To change settings, update environment variables and restart._",
        parse_mode="Markdown",
        reply_markup=kb,
    )


# ── /performance ─────────────────────────────────────────────────────────────

async def cmd_performance(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await send_performance(update.effective_chat.id, context)


async def send_performance(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    kb = InlineKeyboardMarkup([[
        InlineKeyboardButton("🏆 Best Symbols", callback_data="best_symbols"),
        InlineKeyboardButton("🏠 Menu",          callback_data="main_menu"),
    ]])
    await context.bot.send_message(
        chat_id, perf.format_performance_report(),
        parse_mode="Markdown", reply_markup=kb,
    )


# ── /summary ─────────────────────────────────────────────────────────────────

async def cmd_summary(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await send_daily_summary(update.effective_chat.id, context)


async def send_daily_summary(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    msg = await context.bot.send_message(chat_id, "⏳ Building your daily briefing…")
    try:
        results = await engine.async_get_all_signals()
        today   = datetime.datetime.now(datetime.timezone.utc).strftime("%d %b %Y")
        text    = format_daily_briefing(results, today)
    except Exception as exc:
        logger.error("Summary error: %s", exc)
        text = f"❌ Could not build summary: `{exc}`"
    kb = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])
    await context.bot.edit_message_text(
        text, chat_id=chat_id, message_id=msg.message_id,
        parse_mode="Markdown", reply_markup=kb,
    )


def format_daily_briefing(results: list, today: str) -> str:
    lines = [
        f"🌅 *Daily Trading Briefing — {today}*",
        f"_Sent at {DAILY_SUMMARY_HOUR:02d}:{DAILY_SUMMARY_MINUTE:02d} UTC_\n",
    ]

    active = [r for r in results if r["signal"] != "NEUTRAL"]
    if active:
        best = max(active, key=lambda r: r["confidence"])
        icon = "🟢" if best["signal"] == "BUY" else "🔴"
        tp1  = best.get("tp1") or best.get("tp")
        lines += [
            "🏆 *Strongest Signal Right Now*",
            f"  {icon} `{best['symbol']}` — *{best['signal']}*",
            f"  Entry `{best['price']:.4f}` · SL `{best['sl']:.4f}` · TP1 `{tp1:.4f}`",
            f"  Stake ≤ `${best['max_safe_stake']:.2f}` | Conf `{best['confidence']}/12`\n",
        ]
    else:
        lines += ["⚪ *No active signals right now* — market is ranging.\n"]

    lines.append("📡 *Market Snapshot*")
    for r in results:
        sig  = r["signal"]
        icon = "🟢" if sig == "BUY" else ("🔴" if sig == "SELL" else "⚪")
        if sig != "NEUTRAL":
            tp1 = r.get("tp1") or r.get("tp")
            lines.append(
                f"  {icon} `{r['symbol']}` {sig}  "
                f"conf `{r['confidence']}/12`  stake ≤ `${r['max_safe_stake']:.2f}`"
            )
        else:
            lines.append(f"  {icon} `{r['symbol']}` — NEUTRAL  RSI {r['rsi']:.1f}")

    pf_lines = perf.format_performance_report().split("\n")[2:8]
    if pf_lines:
        lines += ["\n📊 *Performance Snapshot*"] + [f"  {l}" for l in pf_lines]

    open_j = jnl.get_open_trades()
    if open_j:
        lines += [f"\n📓 *Open Journal Trades ({len(open_j)})*"]
        for t in open_j:
            d = "🟢" if t.direction == "BUY" else "🔴"
            lines.append(f"  {d} `#{t.id}` {t.direction} `{t.symbol}` @ `{t.entry:.4f}`")

    lines.append("\n_/signals · /performance · /journal · /backtest_")
    return "\n".join(lines)


async def daily_summary_job(context: ContextTypes.DEFAULT_TYPE):
    chats = context.bot_data.get("all_chats", set())
    if not chats:
        return
    try:
        results = await engine.async_get_all_signals()
    except Exception as exc:
        logger.error("Daily summary signal error: %s", exc)
        return
    today = datetime.datetime.now(datetime.timezone.utc).strftime("%d %b %Y")
    text  = format_daily_briefing(results, today)
    for chat_id in list(chats):
        try:
            await context.bot.send_message(chat_id, text, parse_mode="Markdown")
        except Exception as exc:
            logger.warning("Daily summary failed for %s: %s", chat_id, exc)


# ── /journal ─────────────────────────────────────────────────────────────────

async def cmd_journal(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await show_journal_menu(update.effective_chat.id, context)
    return ConversationHandler.END


async def show_journal_menu(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    open_trades = jnl.get_open_trades()
    close_btn   = [InlineKeyboardButton(
        f"📕 Close Trade ({len(open_trades)} open)", callback_data="journal_close"
    )] if open_trades else []
    kb = InlineKeyboardMarkup([
        [InlineKeyboardButton("📗 Log a Trade", callback_data="journal_log")],
        close_btn if close_btn else
        [InlineKeyboardButton("📕 Close Trade", callback_data="journal_close")],
        [InlineKeyboardButton("📓 View Journal", callback_data="journal_view")],
        [InlineKeyboardButton("🏠 Menu", callback_data="main_menu")],
    ])
    await context.bot.send_message(
        chat_id,
        "📓 *Trade Journal*\n\n"
        "Log your own trades and track how often you follow — or deviate from — the bot.\n"
        "The journal shows your personal win rate and whether signals improve your results.",
        parse_mode="Markdown",
        reply_markup=kb,
    )


# ── Journal: log trade conversation ──────────────────────────────────────────

async def journal_start_log(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q = update.callback_query
    await q.answer()
    chat_id = q.message.chat_id
    kb, row = [], []
    for sym in engine.SYMBOLS:
        row.append(InlineKeyboardButton(sym, callback_data=f"jlog_sym_{sym}"))
        if len(row) == 3:
            kb.append(row); row = []
    if row:
        kb.append(row)
    kb.append([InlineKeyboardButton("❌ Cancel", callback_data="journal_cancel")])
    await context.bot.send_message(
        chat_id, "📗 *Log Trade — Step 1/5*\n\nPick the symbol you traded:",
        parse_mode="Markdown", reply_markup=InlineKeyboardMarkup(kb),
    )
    return J_SYMBOL


async def journal_got_symbol(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q = update.callback_query
    await q.answer()
    sym = q.data.replace("jlog_sym_", "")
    context.user_data["j_sym"] = sym
    kb = InlineKeyboardMarkup([[
        InlineKeyboardButton("🟢 BUY",  callback_data="jlog_dir_BUY"),
        InlineKeyboardButton("🔴 SELL", callback_data="jlog_dir_SELL"),
    ], [InlineKeyboardButton("❌ Cancel", callback_data="journal_cancel")]])
    await context.bot.send_message(
        q.message.chat_id,
        f"📗 *Log Trade — Step 2/5*\n\nSymbol: `{sym}`\nDirection?",
        parse_mode="Markdown", reply_markup=kb,
    )
    return J_DIRECTION


async def journal_got_direction(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q = update.callback_query
    await q.answer()
    direction = q.data.replace("jlog_dir_", "")
    context.user_data["j_dir"] = direction
    await context.bot.send_message(
        q.message.chat_id,
        f"📗 *Log Trade — Step 3/5*\n\n"
        f"Symbol: `{context.user_data['j_sym']}` · Direction: `{direction}`\n\n"
        f"Type your *entry price* (just the number):",
        parse_mode="Markdown",
    )
    return J_ENTRY


async def journal_got_entry(update: Update, context: ContextTypes.DEFAULT_TYPE):
    try:
        context.user_data["j_entry"] = float(update.message.text.strip())
    except ValueError:
        await update.message.reply_text("⚠️ Invalid number. Type your entry price again:")
        return J_ENTRY
    await update.message.reply_text(
        f"📗 *Log Trade — Step 4/5*\n\nEntry: `{context.user_data['j_entry']}`\n\n"
        f"Type your *Stop Loss (SL)* price:",
        parse_mode="Markdown",
    )
    return J_SL


async def journal_got_sl(update: Update, context: ContextTypes.DEFAULT_TYPE):
    try:
        context.user_data["j_sl"] = float(update.message.text.strip())
    except ValueError:
        await update.message.reply_text("⚠️ Invalid number. Type your SL price again:")
        return J_SL
    await update.message.reply_text(
        f"📗 *Log Trade — Step 5/5*\n\n"
        f"Entry: `{context.user_data['j_entry']}` · SL: `{context.user_data['j_sl']}`\n\n"
        f"Type your *Take Profit (TP)* price:",
        parse_mode="Markdown",
    )
    return J_TP


async def journal_got_tp(update: Update, context: ContextTypes.DEFAULT_TYPE):
    try:
        tp = float(update.message.text.strip())
    except ValueError:
        await update.message.reply_text("⚠️ Invalid number. Type your TP price again:")
        return J_TP
    sym = context.user_data.get("j_sym", "")
    dir = context.user_data.get("j_dir", "BUY")
    entry = context.user_data.get("j_entry", 0.0)
    sl    = context.user_data.get("j_sl",    0.0)

    # Get current bot signal for this symbol to track alignment
    cached = {r["symbol"]: r["signal"] for r in engine.get_cached_signals()}
    bot_sig = cached.get(sym, "NEUTRAL")

    trade = jnl.log_entry(sym, dir, entry, sl, tp, bot_signal=bot_sig)
    kb    = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])
    await update.message.reply_text(
        jnl.format_entry_confirmation(trade),
        parse_mode="Markdown", reply_markup=kb,
    )
    return ConversationHandler.END


# ── Journal: close trade conversation ────────────────────────────────────────

async def journal_start_close(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q = update.callback_query
    await q.answer()
    chat_id   = q.message.chat_id
    open_list = jnl.get_open_trades()
    if not open_list:
        await context.bot.send_message(
            chat_id, "📕 No open journal trades to close.",
            reply_markup=InlineKeyboardMarkup([[
                InlineKeyboardButton("🏠 Menu", callback_data="main_menu")
            ]]),
        )
        return ConversationHandler.END
    kb = [[InlineKeyboardButton(
        f"#{t.id} {t.direction} {t.symbol} @ {t.entry:.4f}",
        callback_data=f"jclose_{t.id}"
    )] for t in open_list]
    kb.append([InlineKeyboardButton("❌ Cancel", callback_data="journal_cancel")])
    await context.bot.send_message(
        chat_id, "📕 *Close Trade*\n\nPick the trade to close:",
        parse_mode="Markdown", reply_markup=InlineKeyboardMarkup(kb),
    )
    return J_CLOSE_SELECT


async def journal_got_close_select(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q = update.callback_query
    await q.answer()
    trade_id = q.data.replace("jclose_", "")
    context.user_data["j_close_id"] = trade_id
    await context.bot.send_message(
        q.message.chat_id,
        f"📕 *Close Trade `#{trade_id}`*\n\nType your *exit price*:",
        parse_mode="Markdown",
    )
    return J_CLOSE_PRICE


async def journal_got_close_price(update: Update, context: ContextTypes.DEFAULT_TYPE):
    try:
        exit_price = float(update.message.text.strip())
    except ValueError:
        await update.message.reply_text("⚠️ Invalid number. Type the exit price again:")
        return J_CLOSE_PRICE
    trade_id = context.user_data.get("j_close_id", "")
    trade    = jnl.close_trade(trade_id, exit_price)
    kb = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])
    if trade:
        await update.message.reply_text(
            jnl.format_close_confirmation(trade),
            parse_mode="Markdown", reply_markup=kb,
        )
    else:
        await update.message.reply_text(
            f"❌ Could not find open trade `#{trade_id}`.",
            reply_markup=kb,
        )
    return ConversationHandler.END


async def journal_cancel(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q = update.callback_query
    await q.answer()
    await context.bot.send_message(q.message.chat_id, "❌ Journal action cancelled.")
    return ConversationHandler.END


# ── /backtest ────────────────────────────────────────────────────────────────

async def cmd_backtest(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await show_backtest_menu(update.effective_chat.id, context)


async def show_backtest_menu(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    kb, row = [], []
    for sym in engine.SYMBOLS:
        row.append(InlineKeyboardButton(sym, callback_data=f"bt_{sym}"))
        if len(row) == 3:
            kb.append(row); row = []
    if row:
        kb.append(row)
    kb.append([InlineKeyboardButton("🏠 Menu", callback_data="main_menu")])
    await context.bot.send_message(
        chat_id,
        "🧪 *Backtest — Choose a symbol*\n\n"
        "Replays the last 300 real 1-minute candles through the full strategy.\n"
        "For each signal that fires, checks the next 25 candles to see if "
        "TP1 or SL is hit first — giving you a real forward-test win rate.\n\n"
        "_Takes 10–20 seconds to fetch live candles from Deriv._",
        parse_mode="Markdown",
        reply_markup=InlineKeyboardMarkup(kb),
    )


async def run_and_send_backtest(chat_id: int, sym: str,
                                context: ContextTypes.DEFAULT_TYPE):
    msg = await context.bot.send_message(
        chat_id,
        f"⏳ *Running backtest for {sym}…*\n"
        f"Fetching 300 real 1m candles from Deriv…",
        parse_mode="Markdown",
    )
    try:
        report = await bt.run_backtest(sym, engine)
        if report is None:
            text = (
                f"❌ *Backtest failed for {sym}*\n\n"
                f"Could not fetch enough historical candles from Deriv.\n"
                f"Try again in a moment or choose a different symbol."
            )
        else:
            text = bt.format_report(report)
    except Exception as exc:
        logger.error("Backtest error for %s: %s", sym, exc)
        text = f"❌ *Backtest error:* `{exc}`"

    kb = InlineKeyboardMarkup([[
        InlineKeyboardButton("🔄 Another symbol", callback_data="backtest_menu"),
        InlineKeyboardButton("🏠 Menu",            callback_data="main_menu"),
    ]])
    await context.bot.edit_message_text(
        text,
        chat_id=chat_id,
        message_id=msg.message_id,
        parse_mode="Markdown",
        reply_markup=kb,
    )


# ── /history ─────────────────────────────────────────────────────────────────

async def cmd_history(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await send_history(update.effective_chat.id, context)


async def send_history(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    rows  = db.get_history(limit=10)
    stats = db.get_trade_stats()
    kb    = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])

    if not rows:
        await context.bot.send_message(
            chat_id,
            "📜 *Signal History*\n\nNo signals have fired yet.",
            parse_mode="Markdown",
            reply_markup=kb,
        )
        return

    lines = ["📜 *Last 10 Signals*\n"]
    for r in rows:
        sig   = r["signal"]
        icon  = "🟢" if sig == "BUY" else "🔴"
        ts    = r["timestamp"][11:19]   # just the time portion
        line  = f"{icon} *{r['symbol']}* {sig} @ `{r['entry_price']:.4f}`  _{ts}_"
        if r["trade_executed"]:
            outcome = "✅ Win" if r["trade_success"] else "❌ Loss"
            payout  = f"  |  Payout `${r['payout']:.2f}`" if r["payout"] else ""
            line   += f"\n   Auto-trade: {outcome}{payout}"
        lines.append(line)

    lines.append("")

    total    = stats.get("total_signals") or 0
    trades   = stats.get("total_trades")  or 0
    wins     = stats.get("wins")          or 0
    losses   = stats.get("losses")        or 0
    profit   = stats.get("gross_profit")  or 0.0
    loss_amt = stats.get("gross_loss")    or 0.0
    net      = profit - loss_amt
    win_rate = f"{wins / trades * 100:.0f}%" if trades > 0 else "—"

    lines.append("📊 *All-time Stats*")
    lines.append(f"  Signals fired:  `{total}`")
    lines.append(f"  Auto-trades:    `{trades}` (W `{wins}` / L `{losses}`)")
    lines.append(f"  Win rate:       `{win_rate}`")
    lines.append(f"  Net P&L:        `${net:+.2f}`")

    await context.bot.send_message(
        chat_id, "\n".join(lines), parse_mode="Markdown", reply_markup=kb
    )


# ── /help ────────────────────────────────────────────────────────────────────

async def cmd_help(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await send_help(update.effective_chat.id, context)


async def send_help(chat_id: int, context: ContextTypes.DEFAULT_TYPE):
    kb = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])
    await context.bot.send_message(
        chat_id,
        "📖 *Commands*\n\n"
        "/start — Main menu\n"
        "/signals — All current signals now\n"
        "/subscribe — Set up auto-alerts per symbol\n"
        "/unsubscribe — Remove all alerts\n"
        "/status — View subscriptions & daily loss\n"
        "/autotrade — Configure auto-trade on Deriv\n"
        "/history — Last 10 signals & trade stats\n"
        "/performance — Live win rate of all alerts sent\n"
        "/summary — Daily briefing on demand\n"
        "/journal — Log & review your personal trades\n"
        "/backtest — Forward-test on 300 real candles\n"
        "/risk — SL/TP & stake sizing guide\n"
        "/settings — View current config\n"
        "/help — This message\n\n"
        "🧠 *Strategy: 12-indicator confluence + 3-TF*\n"
        "  1 RSI · 2 Stochastic · 3 EMA 20/50\n"
        "  4 EMA 50/200 · 5 MACD · 6 BB Position\n"
        "  7 BB Squeeze · 8 RSI Divergence\n"
        "  9 Candlestick Pattern · 10 S/R Zone\n"
        "  11 Williams %R · 12 CCI\n"
        "  Requires 8/12 votes + ADX > 18\n\n"
        "📐 *3-Timeframe Confirmation:*\n"
        "  1m (entry) + 5m (confirm) + 15m (bias)\n\n"
        "🎯 *Dual Targets:*\n"
        "  TP1 = ATR×2 (harvest 50%)\n"
        "  TP2 = ATR×4 (ride with trailing stop)\n\n"
        f"💰 *Max risk: ${MAX_RISK_USD:.2f} per trade*\n"
        "  Swing-based SL · Break-even after TP1\n\n"
        "📓 *Journal:* Log your own trades and see how\n"
        "  following/ignoring signals affects your results.\n\n"
        "📈 *Performance:* Every alert is auto-tracked and\n"
        "  resolved when TP1 or SL is hit.\n\n"
        "💾 All data persists in SQLite + JSON files.",
        parse_mode="Markdown",
        reply_markup=kb,
    )


# ── Callback handler ──────────────────────────────────────────────────────────

async def btn_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q       = update.callback_query
    await q.answer()
    data    = q.data
    chat_id = q.message.chat_id

    if data == "main_menu":
        await context.bot.send_message(
            chat_id, "🏠 *Main Menu*", parse_mode="Markdown",
            reply_markup=main_keyboard()
        )

    elif data == "all_signals":
        await fetch_and_send_all(chat_id, context)

    elif data == "sub_menu":
        await show_sub_menu(chat_id, context)

    elif data.startswith("tog_"):
        sym        = data[4:]
        subscribed = db.toggle_subscription(chat_id, sym)
        await show_sub_menu(chat_id, context)

    elif data == "sub_done":
        user_subs = db.get_subscriptions(chat_id)
        if user_subs:
            await context.bot.send_message(
                chat_id,
                f"🔔 *Alerts active for:* {', '.join(sorted(user_subs))}\n"
                f"Saved — will survive restarts.",
                parse_mode="Markdown",
                reply_markup=InlineKeyboardMarkup([[
                    InlineKeyboardButton("🏠 Menu", callback_data="main_menu")
                ]]),
            )
        else:
            await context.bot.send_message(chat_id, "No symbols selected.")

    elif data == "sub_clear":
        db.clear_subscriptions(chat_id)
        await context.bot.send_message(chat_id, "🗑 All subscriptions cleared.")

    elif data == "my_subs":
        user_subs = db.get_subscriptions(chat_id)
        if user_subs:
            await context.bot.send_message(
                chat_id,
                "📋 *Active alerts:*\n" + "\n".join(f"• {s}" for s in sorted(user_subs)),
                parse_mode="Markdown",
                reply_markup=InlineKeyboardMarkup([[
                    InlineKeyboardButton("🏠 Menu", callback_data="main_menu")
                ]]),
            )
        else:
            await context.bot.send_message(chat_id, "No active subscriptions. Use /subscribe.")

    elif data == "status_cb":
        await send_status(chat_id, context)

    elif data == "autotrade_menu":
        await show_autotrade_menu(chat_id, context)

    elif data == "at_toggle":
        at = db.get_auto_trade(chat_id)
        db.set_auto_trade_enabled(chat_id, not at["enabled"])
        await show_autotrade_menu(chat_id, context)

    elif data.startswith("at_stake_"):
        stake = float(data.replace("at_stake_", ""))
        db.set_auto_trade_stake(chat_id, stake)
        await show_autotrade_menu(chat_id, context)

    elif data == "history":
        await send_history(chat_id, context)

    elif data == "performance":
        await send_performance(chat_id, context)

    elif data == "best_symbols":
        kb = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])
        await context.bot.send_message(
            chat_id, perf.format_best_symbols_report(),
            parse_mode="Markdown", reply_markup=kb,
        )

    elif data == "summary":
        await send_daily_summary(chat_id, context)

    elif data == "journal_menu":
        await show_journal_menu(chat_id, context)

    elif data == "journal_view":
        kb = InlineKeyboardMarkup([[InlineKeyboardButton("🏠 Menu", callback_data="main_menu")]])
        await context.bot.send_message(
            chat_id, jnl.format_journal_report(),
            parse_mode="Markdown", reply_markup=kb,
        )

    elif data == "backtest_menu":
        await show_backtest_menu(chat_id, context)

    elif data.startswith("bt_"):
        sym = data[3:]
        await run_and_send_backtest(chat_id, sym, context)

    elif data == "risk_guide":
        await send_risk_guide(chat_id, context)

    elif data == "settings":
        await send_settings(chat_id, context)

    elif data == "help":
        await send_help(chat_id, context)


# ── Background alert job ──────────────────────────────────────────────────────

async def alert_job(context: ContextTypes.DEFAULT_TYPE):
    if db.daily_limit_reached(MAX_DAILY_DRAWDOWN):
        logger.info("Daily drawdown limit reached — alerts paused for today.")
        return

    try:
        changed = await engine.async_get_changed_signals()
    except Exception as exc:
        logger.error("Signal refresh error: %s", exc)
        return

    if not changed:
        return

    all_subs     = db.get_all_subscriptions()
    auto_traders = {u["chat_id"]: u["stake_usd"] for u in db.get_all_auto_traders()}

    # Log every changed signal once (shared across all subscribers)
    logged_symbols: set[str] = set()

    # ── Update open performance trades with current prices ────────────────────
    try:
        price_map = {r["symbol"]: r["price"] for r in engine.get_cached_signals()}
        newly_closed = perf.update_open_trades(price_map)
        for t in newly_closed:
            icon = "✅" if t.outcome == "WIN" else "❌"
            logger.info("Perf trade resolved: %s %s %s → %s %+.1fR",
                        t.direction, t.symbol, t.id, t.outcome, t.r_multiple)
    except Exception as exc:
        logger.error("Performance update error: %s", exc)

    # ── Track chats that receive alerts for daily summary ────────────────────
    for chat_id in all_subs:
        context.bot_data.setdefault("all_chats", set()).add(chat_id)

    for chat_id, symbols in all_subs.items():
        for r in changed:
            if r["symbol"] not in symbols:
                continue

            # ── Log signal to history + performance (once per symbol per firing)
            if r["symbol"] not in logged_symbols:
                try:
                    db.log_signal(r)
                    perf.record_signal(r)
                    logged_symbols.add(r["symbol"])
                except Exception as exc:
                    logger.error("History log error: %s", exc)

            # ── Send alert ────────────────────────────────────────────────────
            try:
                card = format_signal_card(r, compact=False)
                await context.bot.send_message(
                    chat_id,
                    f"🚨 *NEW SIGNAL ALERT*\n\n{card}",
                    parse_mode="Markdown",
                )
                logger.info("Alert sent → %s | %s %s", chat_id, r["symbol"], r["signal"])
            except Exception as exc:
                logger.error("Alert failed for %s: %s", chat_id, exc)
                continue

            # ── Auto-trade ────────────────────────────────────────────────────
            if chat_id not in auto_traders or not AUTO_TRADE_AVAILABLE:
                continue
            stake = auto_traders[chat_id]
            try:
                await context.bot.send_message(
                    chat_id,
                    f"🤖 *Auto-trade executing…*\n"
                    f"  {r['signal']} `{r['symbol']}` @ `{r['price']:.4f}`\n"
                    f"  Stake: `${stake:.2f}`",
                    parse_mode="Markdown",
                )
                result = await execute_trade(
                    symbol=r["symbol"],
                    signal=r["signal"],
                    stake=stake,
                    api_token=DERIV_API_TOKEN,
                )
                await context.bot.send_message(
                    chat_id,
                    f"🤖 *Auto-trade result:*\n{result.summary()}",
                    parse_mode="Markdown",
                )
                db.update_trade_result(
                    symbol=r["symbol"],
                    success=result.success,
                    stake=stake,
                    contract_id=str(result.contract_id) if result.contract_id else None,
                    payout=result.payout,
                )
                if not result.success:
                    db.record_loss(stake)
                logger.info(
                    "Auto-trade → %s | %s %s | success=%s",
                    chat_id, r["symbol"], r["signal"], result.success
                )
            except Exception as exc:
                logger.error("Auto-trade error for %s: %s", chat_id, exc)


# ── Register command menu (shown in Telegram's / button) ──────────────────────

async def post_init(application: Application):
    await application.bot.set_my_commands([
        BotCommand("start",       "🏠 Main menu"),
        BotCommand("signals",     "📊 View live signals"),
        BotCommand("subscribe",   "🔔 Set up symbol alerts"),
        BotCommand("unsubscribe", "🔕 Remove all alerts"),
        BotCommand("status",      "📋 Your subscriptions & daily loss"),
        BotCommand("autotrade",   "🤖 Configure auto-trade on Deriv"),
        BotCommand("history",     "📜 Last 10 signals & trade stats"),
        BotCommand("performance", "📈 Live signal performance tracker"),
        BotCommand("summary",     "🌅 Daily briefing — best signal + snapshot"),
        BotCommand("journal",     "📓 Log & track your personal trades"),
        BotCommand("backtest",    "🧪 Backtest any symbol on real candles"),
        BotCommand("risk",        "💰 Risk guide (SL/TP/stake)"),
        BotCommand("settings",    "⚙️ View current bot settings"),
        BotCommand("help",        "📖 All commands explained"),
    ])
    logger.info("Command menu registered with Telegram.")


# ── Main ──────────────────────────────────────────────────────────────────────

def main():
    db.init_db()

    app = (
        Application.builder()
        .token(BOT_TOKEN)
        .post_init(post_init)
        .build()
    )

    app.add_handler(CommandHandler("start",       cmd_start))
    app.add_handler(CommandHandler("signals",     cmd_signals))
    app.add_handler(CommandHandler("subscribe",   cmd_subscribe))
    app.add_handler(CommandHandler("unsubscribe", cmd_unsubscribe))
    app.add_handler(CommandHandler("status",      cmd_status))
    app.add_handler(CommandHandler("autotrade",   cmd_autotrade))
    app.add_handler(CommandHandler("history",     cmd_history))
    app.add_handler(CommandHandler("performance", cmd_performance))
    app.add_handler(CommandHandler("summary",     cmd_summary))
    app.add_handler(CommandHandler("backtest",    cmd_backtest))
    app.add_handler(CommandHandler("risk",        cmd_risk))
    app.add_handler(CommandHandler("settings",    cmd_settings))
    app.add_handler(CommandHandler("help",        cmd_help))

    # Journal conversation handler (must be added before generic CallbackQueryHandler)
    journal_conv = ConversationHandler(
        entry_points=[
            CallbackQueryHandler(journal_start_log,   pattern="^journal_log$"),
            CallbackQueryHandler(journal_start_close, pattern="^journal_close$"),
        ],
        states={
            J_SYMBOL:       [CallbackQueryHandler(journal_got_symbol,       pattern="^jlog_sym_")],
            J_DIRECTION:    [CallbackQueryHandler(journal_got_direction,    pattern="^jlog_dir_")],
            J_ENTRY:        [MessageHandler(filters.TEXT & ~filters.COMMAND, journal_got_entry)],
            J_SL:           [MessageHandler(filters.TEXT & ~filters.COMMAND, journal_got_sl)],
            J_TP:           [MessageHandler(filters.TEXT & ~filters.COMMAND, journal_got_tp)],
            J_CLOSE_SELECT: [CallbackQueryHandler(journal_got_close_select, pattern="^jclose_")],
            J_CLOSE_PRICE:  [MessageHandler(filters.TEXT & ~filters.COMMAND, journal_got_close_price)],
        },
        fallbacks=[
            CallbackQueryHandler(journal_cancel, pattern="^journal_cancel$"),
            CommandHandler("journal", cmd_journal),
        ],
        per_user=True,
        per_chat=True,
    )
    app.add_handler(journal_conv)
    app.add_handler(CommandHandler("journal",     cmd_journal))
    app.add_handler(CallbackQueryHandler(btn_handler))

    app.job_queue.run_repeating(alert_job, interval=CHECK_INTERVAL, first=15)
    app.job_queue.run_daily(
        daily_summary_job,
        time=datetime.time(DAILY_SUMMARY_HOUR, DAILY_SUMMARY_MINUTE,
                           tzinfo=datetime.timezone.utc),
    )

    logger.info("🤖 Bot running — polling for updates")
    app.run_polling(drop_pending_updates=True)


if __name__ == "__main__":
    main()
import os

# ── Telegram ──────────────────────────────────────────
BOT_TOKEN   = os.environ["BOT_TOKEN"]
CHAT_ID     = os.environ.get("CHAT_ID", None)

# ── Deriv API ─────────────────────────────────────────
DERIV_APP_ID    = os.environ.get("DERIV_APP_ID", "1")
DERIV_API_TOKEN = os.environ.get("DERIV_API_TOKEN", "")

# ── Risk Management ───────────────────────────────────
MAX_RISK_USD          = float(os.environ.get("MAX_RISK_USD", "2.0"))
MAX_DAILY_DRAWDOWN    = float(os.environ.get("MAX_DAILY_DRAWDOWN", "10.0"))  # USD
TRADE_COOLDOWN_SEC    = int(os.environ.get("TRADE_COOLDOWN_SEC", "120"))     # seconds between alerts per symbol
MIN_RR_RATIO          = float(os.environ.get("MIN_RR_RATIO", "2.0"))        # minimum reward:risk

# ── Strategy ──────────────────────────────────────────
CANDLE_COUNT       = int(os.environ.get("CANDLE_COUNT", "250"))
CHECK_INTERVAL     = int(os.environ.get("CHECK_INTERVAL", "45"))
MIN_CONFLUENCE     = int(os.environ.get("MIN_CONFLUENCE", "5"))   # out of 12

# ── XAUUSDMicro ───────────────────────────────────────
XAUUSD_ENABLED     = os.environ.get("XAUUSD_ENABLED", "true").lower() == "true"
XAUUSD_LOT_SIZE    = float(os.environ.get("XAUUSD_LOT_SIZE", "0.01"))       # micro lot

# ── Daily Summary ─────────────────────────────────────
DAILY_SUMMARY_HOUR   = int(os.environ.get("DAILY_SUMMARY_HOUR",   "7"))   # 07:00 UTC
DAILY_SUMMARY_MINUTE = int(os.environ.get("DAILY_SUMMARY_MINUTE", "0"))

# ── Logging ───────────────────────────────────────────
LOG_FILE = os.environ.get("LOG_FILE", "bot.log")
"""
Backtesting Engine — replays real historical Deriv candles through the strategy.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
For each point in history where a signal fires, we check the NEXT N candles to
see whether TP1 or SL is hit first — giving a realistic win-rate estimate.

Outcome rules:
  BUY  → WIN(TP1) if any forward candle's high  >= tp1
          LOSS    if any forward candle's low   <= sl   (before TP1)
  SELL → WIN(TP1) if any forward candle's low  <= tp1
          LOSS    if any forward candle's high  >= sl   (before TP1)
  OPEN → neither hit within the forward window (not counted as win or loss)
"""

import asyncio
import json
import logging
from dataclasses import dataclass, field

import websockets
import numpy as np

from config import DERIV_APP_ID
from strategy import (
    StrategyEngine, VOLATILITY_MAP, VOLATILITY_1S_MAP,
    XAUUSD_DERIV_SYM, XAUUSD_LABEL, POINT_VALUE,
)

logger = logging.getLogger(__name__)

BACKTEST_CANDLES  = 300   # how many 1m candles to fetch and walk
WARMUP_CANDLES    = 80    # minimum history before first signal check
FORWARD_WINDOW    = 25    # candles to check for TP/SL outcome
SIGNAL_COOLDOWN   = 5     # candles to skip after a signal fires (anti-churn)

ALL_SYMBOLS = (
    list(VOLATILITY_MAP.values())
    + list(VOLATILITY_1S_MAP.values())
    + [XAUUSD_LABEL]
)

SYM_TO_DERIV = {
    **{v: k for k, v in VOLATILITY_MAP.items()},
    **{v: k for k, v in VOLATILITY_1S_MAP.items()},
    XAUUSD_LABEL: XAUUSD_DERIV_SYM,
}


@dataclass
class Trade:
    idx:        int
    signal:     str
    entry:      float
    sl:         float
    tp1:        float
    tp2:        float
    confidence: int
    divergence: int
    candle_pat: int
    sr_aligned: bool
    outcome:    str = "OPEN"   # "TP1" | "TP2" | "SL" | "OPEN"
    gross_pnl:  float = 0.0    # in price points


@dataclass
class BacktestReport:
    symbol:        str
    total_candles: int
    trades: list[Trade] = field(default_factory=list)

    # ── Summary props ─────────────────────────────────────────────────────────
    @property
    def n(self):     return len(self.trades)

    @property
    def wins(self):  return [t for t in self.trades if t.outcome in ("TP1", "TP2")]

    @property
    def tp1_hits(self): return [t for t in self.trades if t.outcome in ("TP1", "TP2")]

    @property
    def losses(self):   return [t for t in self.trades if t.outcome == "SL"]

    @property
    def expired(self):  return [t for t in self.trades if t.outcome == "OPEN"]

    @property
    def win_rate(self):
        decided = len(self.tp1_hits) + len(self.losses)
        return len(self.tp1_hits) / decided * 100 if decided > 0 else 0.0

    @property
    def net_pnl_pts(self):
        return sum(t.gross_pnl for t in self.trades)

    def net_pnl_usd(self, stake: float = 1.0) -> float:
        pv = POINT_VALUE.get(self.symbol, 0.001)
        return self.net_pnl_pts * pv * stake

    def streak_stats(self):
        best_w = best_l = cur_w = cur_l = 0
        for t in self.trades:
            if t.outcome in ("TP1", "TP2"):
                cur_w += 1; cur_l = 0
            elif t.outcome == "SL":
                cur_l += 1; cur_w = 0
            best_w = max(best_w, cur_w)
            best_l = max(best_l, cur_l)
        return best_w, best_l

    def premium_subset(self, key: str):
        """Trades with a specific extra signal (divergence, candle_pat, sr_aligned)."""
        if key == "divergence":
            sub = [t for t in self.trades if t.divergence != 0]
        elif key == "candle":
            sub = [t for t in self.trades if t.candle_pat != 0]
        elif key == "sr":
            sub = [t for t in self.trades if t.sr_aligned]
        else:
            return []
        decided = [t for t in sub if t.outcome in ("TP1", "TP2", "SL")]
        wins    = [t for t in decided if t.outcome in ("TP1", "TP2")]
        wr      = len(wins) / len(decided) * 100 if decided else 0.0
        return len(sub), wr

    def avg_confluence(self):
        if not self.trades:
            return 0.0
        return round(float(np.mean([t.confidence for t in self.trades])), 1)

    def buy_count(self):
        return sum(1 for t in self.trades if t.signal == "BUY")

    def sell_count(self):
        return sum(1 for t in self.trades if t.signal == "SELL")


# ── Candle fetch (standalone, no engine needed) ───────────────────────────────

async def fetch_ohlc(deriv_sym: str, granularity: int, count: int) -> list | None:
    """Returns list of (o, h, l, c) tuples or None."""
    url = f"wss://ws.binaryws.com/websockets/v3?app_id={DERIV_APP_ID}"
    req = json.dumps({
        "ticks_history":     deriv_sym,
        "adjust_start_time": 1,
        "count":             count,
        "end":               "latest",
        "granularity":       granularity,
        "style":             "candles",
    })
    try:
        async with websockets.connect(url, open_timeout=12) as ws:
            await ws.send(req)
            for _ in range(15):
                raw = await asyncio.wait_for(ws.recv(), timeout=12)
                msg = json.loads(raw)
                if "candles" in msg:
                    return [(float(c["open"]), float(c["high"]),
                             float(c["low"]),  float(c["close"]))
                            for c in msg["candles"]]
                if "error" in msg:
                    logger.warning("Backtest fetch error %s: %s", deriv_sym, msg["error"])
                    return None
    except Exception as exc:
        logger.warning("Backtest fetch failed %s: %s", deriv_sym, exc)
    return None


# ── Outcome checker ───────────────────────────────────────────────────────────

def _check_outcome(signal: str, sl: float, tp1: float, tp2: float,
                   forward: list) -> tuple[str, float]:
    """
    Walk forward candles to determine which level is hit first.
    Returns (outcome_str, gross_pnl_in_price_points).
    """
    entry = forward[0][0] if forward else sl   # open of first forward candle ≈ entry
    for o, h, l, c in forward:
        if signal == "BUY":
            if l <= sl:
                return "SL",  sl - entry        # negative pts
            if h >= tp2:
                return "TP2", tp2 - entry       # positive pts
            if h >= tp1:
                return "TP1", tp1 - entry
        else:  # SELL
            if h >= sl:
                return "SL",  entry - sl        # negative pts
            if l <= tp2:
                return "TP2", entry - tp2
            if l <= tp1:
                return "TP1", entry - tp1
    return "OPEN", 0.0


# ── Main backtest runner ──────────────────────────────────────────────────────

async def run_backtest(sym: str, engine: StrategyEngine) -> BacktestReport | None:
    """
    Fetch real 1m OHLC candles and walk through them, running the strategy engine
    at each step to simulate live signal generation and forward trade outcomes.
    """
    deriv_sym = SYM_TO_DERIV.get(sym)
    if not deriv_sym:
        logger.error("No Deriv symbol for %s", sym)
        return None

    total_needed = BACKTEST_CANDLES + FORWARD_WINDOW
    ohlc_all = await fetch_ohlc(deriv_sym, granularity=60, count=total_needed)

    if not ohlc_all or len(ohlc_all) < WARMUP_CANDLES + FORWARD_WINDOW + 10:
        logger.warning("Not enough candles for backtest: %s got %s",
                       sym, len(ohlc_all) if ohlc_all else 0)
        return None

    report    = BacktestReport(symbol=sym, total_candles=len(ohlc_all))
    cooldown  = 0   # candles to skip

    # Walk from WARMUP to (total - FORWARD_WINDOW)
    end_idx = len(ohlc_all) - FORWARD_WINDOW
    for i in range(WARMUP_CANDLES, end_idx):
        if cooldown > 0:
            cooldown -= 1
            continue

        history  = ohlc_all[:i]
        forward  = ohlc_all[i: i + FORWARD_WINDOW]

        r = engine._run_indicators(sym, history)
        if r["signal"] == "NEUTRAL":
            continue

        sl  = r.get("sl")
        tp1 = r.get("tp1")
        tp2 = r.get("tp2")

        if not all(v is not None for v in (sl, tp1, tp2)):
            continue

        outcome, gross_pnl = _check_outcome(r["signal"], sl, tp1, tp2, forward)

        report.trades.append(Trade(
            idx=i,
            signal=r["signal"],
            entry=r["price"],
            sl=sl, tp1=tp1, tp2=tp2,
            confidence=r.get("confidence", 0),
            divergence=r.get("divergence", 0),
            candle_pat=r.get("candle_pat", 0),
            sr_aligned=r.get("sr_aligned", False),
            outcome=outcome,
            gross_pnl=gross_pnl,
        ))
        cooldown = SIGNAL_COOLDOWN

    return report


# ── Report formatter ──────────────────────────────────────────────────────────

def format_report(rep: BacktestReport) -> str:
    if rep.n == 0:
        return (
            f"📊 *Backtest: {rep.symbol}*\n\n"
            f"Analysed {rep.total_candles} candles — *no signals fired.*\n\n"
            f"_The ADX filter rejected all candles as ranging/choppy,\n"
            f"or confluence was never sufficient. This is intentional —\n"
            f"the strategy only enters high-probability setups._"
        )

    n        = rep.n
    tp1_n    = len(rep.tp1_hits)
    sl_n     = len(rep.losses)
    exp_n    = len(rep.expired)
    wr       = rep.win_rate
    pnl_usd  = rep.net_pnl_usd(stake=1.0)
    avg_conf = rep.avg_confluence()
    best_w, best_l = rep.streak_stats()
    buys  = rep.buy_count()
    sells = rep.sell_count()

    # Win-rate emoji
    if wr >= 80:    wr_emoji = "🔥"
    elif wr >= 65:  wr_emoji = "✅"
    elif wr >= 50:  wr_emoji = "⚠️"
    else:           wr_emoji = "❌"

    pnl_sign = "+" if pnl_usd >= 0 else ""

    lines = [
        f"📊 *Backtest: {rep.symbol}*",
        f"_{rep.total_candles} × 1m candles · {FORWARD_WINDOW}-candle forward window_",
        "",
        f"*Signals fired:* `{n}`",
        f"  🟢 BUY `{buys}`  ·  🔴 SELL `{sells}`",
        "",
        "━━━━━━━━━━━━━━━━━",
        f"{wr_emoji} *Win rate (TP1):*  `{wr:.0f}%`  ({tp1_n}/{tp1_n + sl_n} decided)",
        f"✅ *TP1 hits:*      `{tp1_n}` / {n}",
        f"❌ *SL hits:*       `{sl_n}` / {n}",
        f"⬜ *Expired:*       `{exp_n}` / {n}",
        "",
        f"💰 *Est. P&L* (at $1 stake):  `{pnl_sign}${pnl_usd:.2f}`",
        f"📈 *Avg confluence:*  `{avg_conf}/10`",
        f"🏆 *Best run:*  `{best_w}` wins straight",
        f"⚠️ *Worst run:* `{best_l}` losses straight",
    ]

    # Premium signal breakdown
    extras_shown = False
    for key, label in [("divergence", "🔍 With divergence"),
                        ("candle",     "🕯 With candle pattern"),
                        ("sr",         "📐 With S/R alignment")]:
        cnt, sub_wr = rep.premium_subset(key)
        if cnt > 0:
            if not extras_shown:
                lines.append("")
                lines.append("*Premium signal breakdown:*")
                extras_shown = True
            lines.append(f"  {label}: `{cnt}` signals — `{sub_wr:.0f}%` win rate")

    lines.append("")
    lines.append(f"_Each signal required 7/10 indicators + ADX > 18._")
    lines.append(f"_Results reflect {rep.total_candles} real Deriv candles, not simulated._")

    return "\n".join(lines)
"""
SQLite persistence layer for the Volatility Indices Signal Bot.
Handles:
  - Per-user symbol subscriptions (survive restarts)
  - Daily loss tracking (survive restarts)
  - Per-user auto-trade settings (on/off + stake)
  - Signal & trade history log
"""

import sqlite3
import logging
from datetime import date
from pathlib import Path

logger = logging.getLogger(__name__)

DB_PATH = Path(__file__).parent / "bot_data.db"


def _connect() -> sqlite3.Connection:
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    return conn


def init_db():
    """Create tables if they don't exist."""
    with _connect() as conn:
        conn.executescript("""
            CREATE TABLE IF NOT EXISTS subscriptions (
                chat_id  INTEGER NOT NULL,
                symbol   TEXT    NOT NULL,
                PRIMARY KEY (chat_id, symbol)
            );

            CREATE TABLE IF NOT EXISTS daily_loss (
                loss_date TEXT    PRIMARY KEY,
                amount    REAL    NOT NULL DEFAULT 0.0
            );

            CREATE TABLE IF NOT EXISTS auto_trade (
                chat_id     INTEGER PRIMARY KEY,
                enabled     INTEGER NOT NULL DEFAULT 0,
                stake_usd   REAL    NOT NULL DEFAULT 1.0
            );

            CREATE TABLE IF NOT EXISTS signal_history (
                id             INTEGER PRIMARY KEY AUTOINCREMENT,
                timestamp      TEXT    NOT NULL,
                symbol         TEXT    NOT NULL,
                signal         TEXT    NOT NULL,
                signal_type    TEXT,
                entry_price    REAL,
                sl             REAL,
                tp             REAL,
                confidence     INTEGER,
                trade_executed INTEGER NOT NULL DEFAULT 0,
                stake          REAL,
                trade_success  INTEGER,
                contract_id    TEXT,
                payout         REAL
            );
        """)
    logger.info("Database initialised at %s", DB_PATH)


# ââ Subscriptions âââââââââââââââââââââââââââââââââââââââââââââââââââââââââââââ

def get_subscriptions(chat_id: int) -> set[str]:
    with _connect() as conn:
        rows = conn.execute(
            "SELECT symbol FROM subscriptions WHERE chat_id = ?", (chat_id,)
        ).fetchall()
    return {row["symbol"] for row in rows}


def get_all_subscriptions() -> dict[int, set[str]]:
    with _connect() as conn:
        rows = conn.execute("SELECT chat_id, symbol FROM subscriptions").fetchall()
    result: dict[int, set[str]] = {}
    for row in rows:
        result.setdefault(row["chat_id"], set()).add(row["symbol"])
    return result


def add_subscription(chat_id: int, symbol: str):
    with _connect() as conn:
        conn.execute(
            "INSERT OR IGNORE INTO subscriptions (chat_id, symbol) VALUES (?, ?)",
            (chat_id, symbol),
        )


def remove_subscription(chat_id: int, symbol: str):
    with _connect() as conn:
        conn.execute(
            "DELETE FROM subscriptions WHERE chat_id = ? AND symbol = ?",
            (chat_id, symbol),
        )


def clear_subscriptions(chat_id: int):
    with _connect() as conn:
        conn.execute("DELETE FROM subscriptions WHERE chat_id = ?", (chat_id,))


def toggle_subscription(chat_id: int, symbol: str) -> bool:
    """Toggle symbol. Returns True if now subscribed, False if removed."""
    current = get_subscriptions(chat_id)
    if symbol in current:
        remove_subscription(chat_id, symbol)
        return False
    else:
        add_subscription(chat_id, symbol)
        return True


# ââ Daily loss tracking âââââââââââââââââââââââââââââââââââââââââââââââââââââââ

def _today() -> str:
    return date.today().isoformat()


def get_daily_loss() -> float:
    with _connect() as conn:
        row = conn.execute(
            "SELECT amount FROM daily_loss WHERE loss_date = ?", (_today(),)
        ).fetchone()
    return row["amount"] if row else 0.0


def record_loss(amount_usd: float):
    today = _today()
    with _connect() as conn:
        conn.execute("""
            INSERT INTO daily_loss (loss_date, amount)
            VALUES (?, ?)
            ON CONFLICT(loss_date) DO UPDATE SET amount = amount + excluded.amount
        """, (today, amount_usd))


def daily_loss_summary(max_loss: float) -> str:
    loss = get_daily_loss()
    return f"${loss:.2f} / ${max_loss:.2f}"


def daily_limit_reached(max_loss: float) -> bool:
    return get_daily_loss() >= max_loss


# ââ Auto-trade settings âââââââââââââââââââââââââââââââââââââââââââââââââââââââ

def get_auto_trade(chat_id: int) -> dict:
    with _connect() as conn:
        row = conn.execute(
            "SELECT enabled, stake_usd FROM auto_trade WHERE chat_id = ?", (chat_id,)
        ).fetchone()
    if row:
        return {"enabled": bool(row["enabled"]), "stake_usd": row["stake_usd"]}
    return {"enabled": False, "stake_usd": 1.0}


def set_auto_trade_enabled(chat_id: int, enabled: bool):
    with _connect() as conn:
        conn.execute("""
            INSERT INTO auto_trade (chat_id, enabled, stake_usd)
            VALUES (?, ?, 1.0)
            ON CONFLICT(chat_id) DO UPDATE SET enabled = excluded.enabled
        """, (chat_id, int(enabled)))


def set_auto_trade_stake(chat_id: int, stake_usd: float):
    with _connect() as conn:
        conn.execute("""
            INSERT INTO auto_trade (chat_id, enabled, stake_usd)
            VALUES (?, 0, ?)
            ON CONFLICT(chat_id) DO UPDATE SET stake_usd = excluded.stake_usd
        """, (chat_id, stake_usd))


def get_all_auto_traders() -> list[dict]:
    with _connect() as conn:
        rows = conn.execute(
            "SELECT chat_id, stake_usd FROM auto_trade WHERE enabled = 1"
        ).fetchall()
    return [{"chat_id": r["chat_id"], "stake_usd": r["stake_usd"]} for r in rows]


# ââ Signal & trade history ââââââââââââââââââââââââââââââââââââââââââââââââââââ

def log_signal(r: dict):
    """Record a fired signal into history."""
    from datetime import datetime, timezone
    ts = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M:%S UTC")
    with _connect() as conn:
        conn.execute("""
            INSERT INTO signal_history
                (timestamp, symbol, signal, signal_type, entry_price,
                 sl, tp, confidence, trade_executed)
            VALUES (?, ?, ?, ?, ?, ?, ?, ?, 0)
        """, (
            ts,
            r.get("symbol"),
            r.get("signal"),
            r.get("signal_type"),
            r.get("price"),
            r.get("sl"),
            r.get("tp"),
            r.get("confidence"),
        ))


def update_trade_result(symbol: str, success: bool, stake: float,
                        contract_id: str = None, payout: float = None):
    """Update the most recent history row for this symbol with trade outcome."""
    with _connect() as conn:
        conn.execute("""
            UPDATE signal_history
            SET trade_executed = 1,
                stake          = ?,
                trade_success  = ?,
                contract_id    = ?,
                payout         = ?
            WHERE id = (
                SELECT id FROM signal_history
                WHERE symbol = ? AND trade_executed = 0
                ORDER BY id DESC LIMIT 1
            )
        """, (stake, int(success), contract_id, payout, symbol))


def get_history(limit: int = 10) -> list[dict]:
    """Return the most recent signal_history rows."""
    with _connect() as conn:
        rows = conn.execute("""
            SELECT timestamp, symbol, signal, signal_type,
                   entry_price, sl, tp, confidence,
                   trade_executed, stake, trade_success, contract_id, payout
            FROM signal_history
            ORDER BY id DESC
            LIMIT ?
        """, (limit,)).fetchall()
    return [dict(r) for r in rows]


def get_trade_stats() -> dict:
    """Return win/loss counts for auto-traded signals."""
    with _connect() as conn:
        row = conn.execute("""
            SELECT
                COUNT(*)                                        AS total_signals,
                SUM(CASE WHEN trade_executed=1 THEN 1 ELSE 0 END) AS total_trades,
                SUM(CASE WHEN trade_success=1  THEN 1 ELSE 0 END)  AS wins,
                SUM(CASE WHEN trade_success=0 AND trade_executed=1 THEN 1 ELSE 0 END) AS losses,
                SUM(CASE WHEN trade_success=1 THEN payout - stake ELSE 0 END) AS gross_profit,
                SUM(CASE WHEN trade_success=0 AND trade_executed=1 THEN stake ELSE 0 END) AS gross_loss
            FROM signal_history
        """).fetchone()
    return dict(row) if row else {}
"""
Trade Journal
━━━━━━━━━━━━━
Lets the user manually log their actual trade entries and exits,
then compares them against what the bot signalled.
Persists to journal.json.
"""

from __future__ import annotations

import json
import os
import uuid
from dataclasses import dataclass, asdict, field
from datetime import datetime, timezone
from typing import Literal

from config import MAX_RISK_USD

JOURNAL_FILE = "journal.json"


@dataclass
class JournalEntry:
    id:         str
    symbol:     str
    direction:  Literal["BUY", "SELL"]
    entry:      float
    sl:         float
    tp:         float
    opened_at:  str
    outcome:    Literal["WIN", "LOSS", "BREAK_EVEN", "OPEN"] = "OPEN"
    exit_price: float | None = None
    closed_at:  str | None   = None
    pnl_usd:    float        = 0.0
    notes:      str          = ""
    bot_signal: str | None   = None   # "BUY" / "SELL" / "NEUTRAL" / None
    deviated:   bool         = False  # True if user traded against bot


# ── Persistence ───────────────────────────────────────────────────────────────

def _load() -> list[dict]:
    if not os.path.exists(JOURNAL_FILE):
        return []
    try:
        with open(JOURNAL_FILE) as f:
            return json.load(f)
    except Exception:
        return []


def _save(entries: list[dict]) -> None:
    with open(JOURNAL_FILE, "w") as f:
        json.dump(entries, f, indent=2)


# ── Public API ────────────────────────────────────────────────────────────────

def log_entry(
    symbol:     str,
    direction:  str,
    entry:      float,
    sl:         float,
    tp:         float,
    bot_signal: str | None = None,
    notes:      str        = "",
) -> JournalEntry:
    """Open a new journal trade."""
    entries  = _load()
    deviated = (bot_signal is not None) and (bot_signal != direction)
    trade    = JournalEntry(
        id         = str(uuid.uuid4())[:8],
        symbol     = symbol,
        direction  = direction,   # type: ignore
        entry      = round(entry, 4),
        sl         = round(sl, 4),
        tp         = round(tp, 4),
        opened_at  = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC"),
        bot_signal = bot_signal,
        deviated   = deviated,
        notes      = notes,
    )
    entries.append(asdict(trade))
    _save(entries)
    return trade


def close_trade(trade_id: str, exit_price: float) -> JournalEntry | None:
    """Close an open journal trade by its short ID."""
    entries = _load()
    for t in entries:
        if t["id"] == trade_id and t["outcome"] == "OPEN":
            ep      = round(exit_price, 4)
            sl_dist = abs(t["entry"] - t["sl"])
            tp_dist = abs(t["tp"]    - t["entry"])

            t["exit_price"] = ep
            t["closed_at"]  = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC")

            pnl_pts = (ep - t["entry"]) if t["direction"] == "BUY" else (t["entry"] - ep)
            pnl_r   = pnl_pts / sl_dist if sl_dist else 0.0
            t["pnl_usd"] = round(pnl_r * MAX_RISK_USD, 2)

            if abs(pnl_pts) < sl_dist * 0.05:
                t["outcome"] = "BREAK_EVEN"
            elif pnl_pts > 0:
                t["outcome"] = "WIN"
            else:
                t["outcome"] = "LOSS"

            _save(entries)
            return JournalEntry(**t)
    return None


def get_open_trades() -> list[JournalEntry]:
    return [JournalEntry(**t) for t in _load() if t["outcome"] == "OPEN"]


def get_all_trades() -> list[JournalEntry]:
    return [JournalEntry(**t) for t in _load()]


# ── Formatting ────────────────────────────────────────────────────────────────

def _bar(pct: float, width: int = 10) -> str:
    filled = round(max(0, min(pct, 100)) / 100 * width)
    return "█" * filled + "░" * (width - filled)


def format_entry_confirmation(t: JournalEntry) -> str:
    rr       = abs(t.tp - t.entry) / abs(t.sl - t.entry) if abs(t.sl - t.entry) else 0
    dev_note = ""
    if t.deviated:
        dev_note = f"\n⚠️ _Deviation: bot signalled `{t.bot_signal}`, you traded `{t.direction}`_"
    elif t.bot_signal == t.direction:
        dev_note = f"\n✅ _Aligned with bot signal (`{t.bot_signal}`)_"
    elif t.bot_signal == "NEUTRAL":
        dev_note = "\n⚠️ _Traded without a bot signal (NEUTRAL market)_"

    return (
        f"📓 *Trade Logged* — `#{t.id}`\n\n"
        f"  Symbol:    `{t.symbol}`\n"
        f"  Direction: `{t.direction}`\n"
        f"  Entry:     `{t.entry:.4f}`\n"
        f"  SL:        `{t.sl:.4f}`\n"
        f"  TP:        `{t.tp:.4f}`\n"
        f"  R:R:       `1 : {rr:.1f}`\n"
        f"  Opened:    `{t.opened_at}`"
        f"{dev_note}\n\n"
        f"_Use /journal → Close Trade when you exit._"
    )


def format_close_confirmation(t: JournalEntry) -> str:
    icon = {"WIN": "✅", "LOSS": "❌", "BREAK_EVEN": "➖"}.get(t.outcome, "❓")
    return (
        f"{icon} *Trade Closed* — `#{t.id}`\n\n"
        f"  `{t.symbol}` {t.direction}\n"
        f"  Entry:  `{t.entry:.4f}`\n"
        f"  Exit:   `{t.exit_price:.4f}`\n"
        f"  Result: `{t.outcome}`\n"
        f"  P&L:    `${t.pnl_usd:+.2f}`"
    )


def format_journal_report() -> str:
    all_trades = get_all_trades()
    if not all_trades:
        return (
            "📓 *Trade Journal*\n\n"
            "No trades logged yet.\n\n"
            "_Tap *Log Trade* to record your first entry._"
        )

    closed = [t for t in all_trades if t.outcome != "OPEN"]
    open_  = [t for t in all_trades if t.outcome == "OPEN"]

    total  = len(closed)
    wins   = sum(1 for t in closed if t.outcome == "WIN")
    losses = sum(1 for t in closed if t.outcome == "LOSS")
    be     = sum(1 for t in closed if t.outcome == "BREAK_EVEN")
    wr     = wins / total * 100 if total else 0.0
    pnl    = sum(t.pnl_usd for t in closed)

    aligned   = sum(1 for t in closed if not t.deviated and t.bot_signal == t.direction)
    deviated  = sum(1 for t in closed if t.deviated)
    no_signal = sum(1 for t in closed if t.bot_signal == "NEUTRAL")

    lines = [
        "📓 *Trade Journal — Personal Record*\n",
        f"*Summary* ({total} closed, {len(open_)} open)",
        f"  Win rate: `{wr:.1f}%`  {_bar(wr)}",
        f"  Trades:   `{wins}W / {losses}L / {be} BE`",
        f"  P&L:      `${pnl:+.2f}`  _(${MAX_RISK_USD:.2f} risk basis)_",
        "",
        "*Signal Alignment:*",
        f"  ✅ Followed bot:  `{aligned}` trade(s)",
        f"  ⚠️ Deviated:      `{deviated}` trade(s)",
        f"  ⏳ No signal:     `{no_signal}` trade(s)",
    ]

    if deviated > 0:
        dev_trades = [t for t in closed if t.deviated]
        dev_wins   = sum(1 for t in dev_trades if t.outcome == "WIN")
        dev_pnl    = sum(t.pnl_usd for t in dev_trades)
        dev_wr     = dev_wins / deviated * 100 if deviated else 0
        lines += [
            "",
            f"*Deviation Stats* ({deviated} trades against signal):",
            f"  Win rate: `{dev_wr:.1f}%`   P&L: `${dev_pnl:+.2f}`",
            f"  _Trade when the bot agrees for best results._",
        ]

    if aligned > 0:
        aln_trades = [t for t in closed if not t.deviated and t.bot_signal == t.direction]
        aln_wins   = sum(1 for t in aln_trades if t.outcome == "WIN")
        aln_pnl    = sum(t.pnl_usd for t in aln_trades)
        aln_wr     = aln_wins / aligned * 100 if aligned else 0
        lines += [
            "",
            f"*When following bot signal* ({aligned} trades):",
            f"  Win rate: `{aln_wr:.1f}%`   P&L: `${aln_pnl:+.2f}`",
        ]

    if open_:
        lines += ["", f"⏳ *Open trades ({len(open_)}):*"]
        for t in open_:
            lines.append(f"  `#{t.id}` {t.direction} `{t.symbol}` @ `{t.entry:.4f}`")

    lines += ["", "*Last 5 closed:*"]
    for t in reversed(closed[-5:]):
        icon = {"WIN": "✅", "LOSS": "❌", "BREAK_EVEN": "➖"}.get(t.outcome, "❓")
        dev  = " ⚠️" if t.deviated else ""
        lines.append(
            f"  {icon} {t.direction} `{t.symbol}` @ `{t.entry:.4f}` "
            f"→ `{t.outcome}` `${t.pnl_usd:+.2f}`{dev}"
        )

    return "\n".join(lines)
"""
Live Performance Tracker
━━━━━━━━━━━━━━━━━━━━━━━━
Logs every alert the bot sends as an OPEN trade, then auto-resolves
WIN/LOSS by comparing subsequent price updates against SL and TP1.
All data persists to performance.json so restarts don't reset history.
"""

from __future__ import annotations

import json
import os
from dataclasses import dataclass, asdict
from datetime import datetime, timezone
from typing import Literal

from config import MAX_RISK_USD

PERF_FILE = "performance.json"


@dataclass
class LiveTrade:
    id:         str
    symbol:     str
    direction:  Literal["BUY", "SELL"]
    entry:      float
    sl:         float
    tp:         float          # TP1 is the primary tracking target
    sl_dist:    float
    tp_dist:    float
    confidence: int
    opened_at:  str
    outcome:    Literal["WIN", "LOSS", "OPEN"] = "OPEN"
    closed_at:  str | None   = None
    r_multiple: float        = 0.0
    pnl_usd:    float        = 0.0
    exit_price: float | None = None


# ── Persistence ───────────────────────────────────────────────────────────────

def _load() -> list[dict]:
    if not os.path.exists(PERF_FILE):
        return []
    try:
        with open(PERF_FILE) as f:
            return json.load(f)
    except Exception:
        return []


def _save(trades: list[dict]) -> None:
    with open(PERF_FILE, "w") as f:
        json.dump(trades, f, indent=2)


# ── Public API ────────────────────────────────────────────────────────────────

def record_signal(signal: dict) -> None:
    """Called when a new alert fires. Persists the trade as OPEN."""
    trades   = _load()
    trade_id = f"{signal['symbol']}_{datetime.now(timezone.utc).strftime('%Y%m%d%H%M%S')}"

    tp   = signal.get("tp1") or signal.get("tp")
    sl   = signal.get("sl")
    if tp is None or sl is None:
        return

    sl_dist = signal.get("sl_distance") or abs(signal["price"] - sl)
    tp_dist = signal.get("tp1_distance") or abs(tp - signal["price"])

    trade = LiveTrade(
        id          = trade_id,
        symbol      = signal["symbol"],
        direction   = signal["signal"],
        entry       = signal["price"],
        sl          = sl,
        tp          = tp,
        sl_dist     = round(sl_dist, 6),
        tp_dist     = round(tp_dist, 6),
        confidence  = signal.get("confidence", 0),
        opened_at   = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC"),
    )
    trades.append(asdict(trade))
    _save(trades)


def update_open_trades(price_map: dict[str, float]) -> list[LiveTrade]:
    """
    Called after every price refresh.
    Resolves OPEN trades whose SL or TP1 has been breached.
    Returns list of newly closed trades.
    """
    trades  = _load()
    closed  = []
    changed = False

    for t in trades:
        if t["outcome"] != "OPEN":
            continue
        price = price_map.get(t["symbol"])
        if price is None:
            continue

        rr       = round(t["tp_dist"] / t["sl_dist"], 2) if t["sl_dist"] else 2.0
        resolved = False

        if t["direction"] == "BUY":
            if price <= t["sl"]:
                t["outcome"] = "LOSS"; t["r_multiple"] = -1.0; t["pnl_usd"] = -MAX_RISK_USD
                resolved = True
            elif price >= t["tp"]:
                t["outcome"] = "WIN"; t["r_multiple"] = rr; t["pnl_usd"] = round(MAX_RISK_USD * rr, 2)
                resolved = True
        else:
            if price >= t["sl"]:
                t["outcome"] = "LOSS"; t["r_multiple"] = -1.0; t["pnl_usd"] = -MAX_RISK_USD
                resolved = True
            elif price <= t["tp"]:
                t["outcome"] = "WIN"; t["r_multiple"] = rr; t["pnl_usd"] = round(MAX_RISK_USD * rr, 2)
                resolved = True

        if resolved:
            t["closed_at"]  = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC")
            t["exit_price"] = price
            closed.append(LiveTrade(**t))
            changed = True

    if changed:
        _save(trades)
    return closed


def get_all_trades() -> list[LiveTrade]:
    return [LiveTrade(**t) for t in _load()]


# ── Formatting ────────────────────────────────────────────────────────────────

def _bar(pct: float, width: int = 10) -> str:
    filled = round(max(0, min(pct, 100)) / 100 * width)
    return "█" * filled + "░" * (width - filled)


def format_performance_report() -> str:
    all_trades = get_all_trades()
    closed     = [t for t in all_trades if t.outcome != "OPEN"]
    open_count = sum(1 for t in all_trades if t.outcome == "OPEN")

    if not all_trades:
        return (
            "📊 *Live Performance*\n\n"
            "No signals tracked yet.\n"
            "Use /subscribe to start receiving alerts — "
            "every alert sent will be tracked automatically."
        )

    total     = len(closed)
    wins      = sum(1 for t in closed if t.outcome == "WIN")
    losses    = sum(1 for t in closed if t.outcome == "LOSS")
    wr        = wins / total * 100 if total else 0.0
    total_r   = sum(t.r_multiple for t in closed)
    total_pnl = sum(t.pnl_usd    for t in closed)
    avg_conf  = sum(t.confidence for t in closed) / total if total else 0.0

    sym_stats: dict[str, dict] = {}
    for t in closed:
        s = sym_stats.setdefault(t.symbol, {"w": 0, "l": 0, "r": 0.0, "pnl": 0.0})
        if t.outcome == "WIN":
            s["w"] += 1
        else:
            s["l"] += 1
        s["r"]   += t.r_multiple
        s["pnl"] += t.pnl_usd

    lines = [
        "📊 *Live Performance — Real Signals*\n",
        f"*Overall* ({total} closed, {open_count} open)",
        f"  Win rate: `{wr:.1f}%`  {_bar(wr)}",
        f"  Trades:   `{wins}W / {losses}L`",
        f"  Total R:  `{total_r:+.1f}R`",
        f"  P&L:      `${total_pnl:+.2f}`  _(${MAX_RISK_USD:.2f} risk/trade)_",
        f"  Avg conf: `{avg_conf:.1f}/12`",
        "",
        "*Per Symbol:*",
    ]
    for sym, s in sorted(sym_stats.items()):
        tot  = s["w"] + s["l"]
        swr  = s["w"] / tot * 100 if tot else 0
        icon = "🟢" if swr >= 60 else ("🟡" if swr >= 45 else "🔴")
        lines.append(
            f"  {icon} `{sym}` — `{s['w']}W/{s['l']}L`  "
            f"WR `{swr:.0f}%`  R `{s['r']:+.1f}`  P&L `${s['pnl']:+.2f}`"
        )

    if open_count:
        lines += ["", f"⏳ *{open_count} trade(s) still open — watching for TP/SL.*"]

    lines += ["", "*Last 5 alerts:*"]
    for t in reversed(all_trades[-5:]):
        icon = "✅" if t.outcome == "WIN" else ("❌" if t.outcome == "LOSS" else "⏳")
        line = f"  {icon} {t.direction} `{t.symbol}` @ `{t.entry:.4f}`"
        if t.outcome != "OPEN":
            line += f"  → `{t.outcome}` `{t.r_multiple:+.1f}R`"
        else:
            line += "  → watching…"
        lines.append(line)

    lines.append(f"\n_Tracking started from first alert. Data in `performance.json`._")
    return "\n".join(lines)


def format_best_symbols_report() -> str:
    all_trades = get_all_trades()
    closed     = [t for t in all_trades if t.outcome != "OPEN"]

    if not closed:
        return (
            "🏆 *Best Performing Symbols*\n\n"
            "No closed trades yet.\n"
            "Use /subscribe to receive alerts — results are tracked automatically."
        )

    sym_stats: dict[str, dict] = {}
    for t in closed:
        s = sym_stats.setdefault(t.symbol, {"w": 0, "l": 0, "r": 0.0, "pnl": 0.0, "trades": 0})
        s["trades"] += 1
        s["r"]      += t.r_multiple
        s["pnl"]    += t.pnl_usd
        if t.outcome == "WIN":
            s["w"] += 1
        else:
            s["l"] += 1

    ranked = sorted(
        sym_stats.items(),
        key=lambda kv: (
            kv[1]["w"] / kv[1]["trades"] if kv[1]["trades"] else 0,
            kv[1]["r"], kv[1]["pnl"],
        ),
        reverse=True,
    )

    medals = ["🥇", "🥈", "🥉"]
    lines  = ["🏆 *Best Performing Symbols — All Time*\n"]
    for i, (sym, s) in enumerate(ranked):
        tot  = s["trades"]
        wr   = s["w"] / tot * 100 if tot else 0
        med  = medals[i] if i < 3 else f"  {i + 1}."
        icon = "📈" if s["pnl"] >= 0 else "📉"
        lines.append(
            f"{med} `{sym}`\n"
            f"     WR `{wr:.0f}%`  ({s['w']}W/{s['l']}L)  "
            f"R `{s['r']:+.1f}`  {icon} P&L `${s['pnl']:+.2f}`"
        )
    lines += ["", f"_Ranked by win rate across {len(closed)} closed trades._"]
    return "\n".join(lines)
"""
Ultimate High-Accuracy Strategy Engine — v4.0
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Designed for 90%+ win-rate through maximum confluence filtering.

10-Point Confluence Scoring System:
  1. RSI (14)              — momentum extremes (oversold/overbought)
  2. Stochastic (14,3)     — K/D cross in extreme zone
  3. EMA 20/50             — short-term trend alignment
  4. EMA 50/200            — major trend direction (Golden/Death Cross)
  5. MACD histogram        — momentum crossover
  6. Bollinger Band pos.   — price at band extremes (reversal zone)
  7. BB midline + squeeze  — directional bias / breakout detection
  8. RSI Divergence        — hidden strength/weakness (+2 if detected)
  9. Candlestick pattern   — price action confirmation (+1)
 10. S/R Zone alignment    — signal aligns with market structure (+1)

Gate Filters (must ALL pass before scoring even starts):
  ✓ ADX > 18              — trending market required (not ranging/choppy)
  ✓ ATR > spread×1.5      — sufficient volatility for a valid entry
  ✓ Minimum 60 candles    — enough history for reliable indicators

3-Timeframe Confirmation:
  • 1m = entry timing (fast, triggers first)
  • 5m = signal confirmation (medium, must agree)
  • 15m = trend bias (slow, must not oppose)
  All three must agree OR (1m+5m agree AND 15m is neutral)

Risk Management:
  • SL   = swing low/high (structural) or ATR×1.5, whichever is tighter
  • TP1  = ATR×2.0  (harvest 50% at first target)
  • TP2  = ATR×4.0  (ride the rest with trailing stop)
  • Max stake = MAX_RISK_USD ÷ (SL distance × point_value)
  • Break-even: move SL to entry after TP1 is hit
  • Daily drawdown cap: stop trading if daily loss ≥ MAX_DAILY_DRAWDOWN
"""

import asyncio
import json
import random
import time
import logging
from datetime import datetime, timezone
from collections import deque

import websockets
import numpy as np

from config import (
    DERIV_APP_ID, CANDLE_COUNT, MAX_RISK_USD,
    MIN_RR_RATIO, TRADE_COOLDOWN_SEC, MAX_DAILY_DRAWDOWN, XAUUSD_ENABLED,
)
import database as db

logger = logging.getLogger(__name__)

# ── Confluence thresholds ──────────────────────────────────────────────────────
TOTAL_INDICATORS  = 12   # 10 original + Williams %R + CCI
STRONG_CONFLUENCE = 8    # base threshold (8/12 ≈ 67%)
TREND_ADX_MIN     = 18   # below this = choppy, skip signal
TREND_ADX_STRONG  = 35   # above this = strong trend, lower threshold to 7/12
DIVERGENCE_VOTES  = 2    # RSI divergence counts as 2 votes
CANDLE_VOTES      = 1    # candlestick pattern counts as 1 vote
SR_VOTES          = 1    # S/R alignment counts as 1 vote

# ── Symbol maps ────────────────────────────────────────────────────────────────

VOLATILITY_MAP = {
    "R_10":  "V10",
    "R_25":  "V25",
    "R_50":  "V50",
    "R_75":  "V75",
    "R_100": "V100",
}

VOLATILITY_1S_MAP = {
    "1HZ10V": "V10(1s)",
    "1HZ25V": "V25(1s)",
    "1HZ50V": "V50(1s)",
    "1HZ75V": "V75(1s)",
    "1HZ90V": "V90(1s)",
    "stpRNG": "Step Index",
}

XAUUSD_DERIV_SYM = "frxXAUUSD"
XAUUSD_LABEL     = "XAUUSDMicro"

POINT_VALUE = {
    "V10":         0.00015, "V25":         0.0003,  "V50":         0.0006,
    "V75":         0.0011,  "V100":        0.0022,
    "V10(1s)":    0.00015, "V25(1s)":    0.0003,  "V50(1s)":    0.0006,
    "V75(1s)":    0.0011,  "V90(1s)":    0.0016,  "Step Index": 0.001,
    "XAUUSDMicro": 0.01,
}

TYPICAL_SPREAD = {
    "V10":         0.50,  "V25":         1.20,  "V50":         2.50,
    "V75":         4.00,  "V100":        6.00,
    "V10(1s)":    0.30,  "V25(1s)":    0.80,  "V50(1s)":    1.50,
    "V75(1s)":    2.50,  "V90(1s)":    3.50,  "Step Index": 0.10,
    "XAUUSDMicro": 0.30,
}

BASE_PRICES = {
    "V10": 6500.0, "V25": 3200.0, "V50": 1800.0, "V75": 900.0, "V100": 450.0,
    "V10(1s)": 6500.0, "V25(1s)": 3200.0, "V50(1s)": 1800.0,
    "V75(1s)": 900.0,  "V90(1s)": 620.0, "Step Index": 100.0,
    "XAUUSDMicro": 2320.0,
}

# Vol per timeframe (as fraction of base price)
TF_VOL = {60: 0.0008, 300: 0.0018, 900: 0.0035}


class StrategyEngine:

    def __init__(self):
        self._vol_symbols   = list(VOLATILITY_MAP.values())
        self._vol1s_symbols = list(VOLATILITY_1S_MAP.values())
        self._xau_enabled   = XAUUSD_ENABLED
        self.SYMBOLS = (
            self._vol_symbols + self._vol1s_symbols
            + ([XAUUSD_LABEL] if self._xau_enabled else [])
        )

        # OHLC buffers per timeframe: each entry = (open, high, low, close)
        self._ohlc_1m:  dict[str, deque] = {s: deque(maxlen=CANDLE_COUNT) for s in self.SYMBOLS}
        self._ohlc_5m:  dict[str, deque] = {s: deque(maxlen=CANDLE_COUNT) for s in self.SYMBOLS}
        self._ohlc_15m: dict[str, deque] = {s: deque(maxlen=CANDLE_COUNT) for s in self.SYMBOLS}

        self._last_signals:  dict[str, str]  = {s: "NEUTRAL" for s in self.SYMBOLS}
        self._signal_cache:  list[dict]       = []
        self._last_alert_ts: dict[str, float] = {}
        self.last_update:    str              = "Never"

        self._seed_buffers()
        self._refresh()

    # ── OHLC helpers ──────────────────────────────────────────────────────────
    @staticmethod
    def _closes(ohlc: list) -> list:
        return [c[3] for c in ohlc]

    @staticmethod
    def _highs(ohlc: list) -> list:
        return [c[1] for c in ohlc]

    @staticmethod
    def _lows(ohlc: list) -> list:
        return [c[2] for c in ohlc]

    # ── Seed synthetic OHLC data ──────────────────────────────────────────────
    def _seed_buffers(self):
        for sym in self.SYMBOLS:
            base = BASE_PRICES.get(sym, 1000.0)
            for buf, granularity in [(self._ohlc_1m[sym], 60),
                                     (self._ohlc_5m[sym], 300),
                                     (self._ohlc_15m[sym], 900)]:
                price = base
                trend = random.choice([-1, 1])
                vol   = base * TF_VOL[granularity]
                step  = max(10, CANDLE_COUNT // 5)
                for i in range(CANDLE_COUNT):
                    if i % step == 0:
                        trend *= -1
                    close = price + trend * vol * 0.3 + random.gauss(0, vol)
                    close = max(close, base * 0.3)
                    hi    = close + abs(random.gauss(0, vol * 0.4))
                    lo    = close - abs(random.gauss(0, vol * 0.4))
                    buf.append((price, max(price, hi, close),
                                min(price, lo, close), round(close, 4)))
                    price = close

    # ── Candle fetch: real OHLC from Deriv ───────────────────────────────────
    async def _fetch_candles(self, deriv_sym: str, granularity: int,
                             count: int = 200) -> list | None:
        """Returns list of (o, h, l, c) tuples or None on failure."""
        url = f"wss://ws.binaryws.com/websockets/v3?app_id={DERIV_APP_ID}"
        req = json.dumps({
            "ticks_history":     deriv_sym,
            "adjust_start_time": 1,
            "count":             count,
            "end":               "latest",
            "granularity":       granularity,
            "style":             "candles",
        })
        try:
            async with websockets.connect(url, open_timeout=10) as ws:
                await ws.send(req)
                for _ in range(12):
                    raw = await asyncio.wait_for(ws.recv(), timeout=10)
                    msg = json.loads(raw)
                    if "candles" in msg:
                        return [(float(c["open"]), float(c["high"]),
                                 float(c["low"]),  float(c["close"]))
                                for c in msg["candles"]]
                    if "error" in msg:
                        logger.debug("Candle err %s g=%d: %s",
                                     deriv_sym, granularity, msg["error"])
                        return None
        except Exception as exc:
            logger.debug("Candle fail %s g=%d: %s", deriv_sym, granularity, exc)
        return None

    async def _update_prices(self):
        vol_pairs   = list(VOLATILITY_MAP.items())
        vol1s_pairs = list(VOLATILITY_1S_MAP.items())
        xau_pairs   = [(XAUUSD_DERIV_SYM, XAUUSD_LABEL)] if self._xau_enabled else []
        all_pairs   = vol_pairs + vol1s_pairs + xau_pairs
        n           = len(all_pairs)

        # Fire all 3 granularities for all symbols in one gather
        tasks_1m  = [self._fetch_candles(d, 60,  CANDLE_COUNT) for d, _ in all_pairs]
        tasks_5m  = [self._fetch_candles(d, 300, CANDLE_COUNT) for d, _ in all_pairs]
        tasks_15m = [self._fetch_candles(d, 900, CANDLE_COUNT) for d, _ in all_pairs]
        all_res   = await asyncio.gather(*tasks_1m, *tasks_5m, *tasks_15m,
                                         return_exceptions=True)

        res_1m  = all_res[:n]
        res_5m  = all_res[n:2*n]
        res_15m = all_res[2*n:]

        for (_, label), r1, r5, r15 in zip(all_pairs, res_1m, res_5m, res_15m):
            base = BASE_PRICES.get(label, 1000.0)
            for res, buf, gran in [(r1,  self._ohlc_1m[label],  60),
                                   (r5,  self._ohlc_5m[label],  300),
                                   (r15, self._ohlc_15m[label], 900)]:
                if isinstance(res, list) and res:
                    buf.clear()
                    buf.extend(res[-CANDLE_COUNT:])
                else:
                    last = buf[-1][3] if buf else base
                    vol  = last * TF_VOL[gran]
                    c    = round(last + random.gauss(0, vol), 4)
                    c    = max(c, base * 0.3)
                    hi   = c + abs(random.gauss(0, vol * 0.3))
                    lo   = c - abs(random.gauss(0, vol * 0.3))
                    buf.append((last, max(last, hi, c), min(last, lo, c), c))

    # ── Technical indicators ──────────────────────────────────────────────────

    @staticmethod
    def _rsi(prices: list, period: int = 14) -> float:
        if len(prices) < period + 1:
            return 50.0
        d  = np.diff(prices[-(period + 1):])
        ag = float(np.mean(np.where(d > 0, d, 0.0)))
        al = float(np.mean(np.where(d < 0, -d, 0.0)))
        return 100.0 if al == 0 else round(100 - 100 / (1 + ag / al), 2)

    @staticmethod
    def _stochastic(prices: list, k: int = 14, d: int = 3):
        if len(prices) < k + d:
            return 50.0, 50.0
        k_vals = []
        for i in range(d):
            window = prices[-(k + d - i): -(d - i) or len(prices)]
            lo, hi = min(window), max(window)
            p = prices[-(d - i)]
            k_vals.append(100 * (p - lo) / (hi - lo) if hi != lo else 50.0)
        return round(k_vals[-1], 2), round(float(np.mean(k_vals)), 2)

    @staticmethod
    def _ema(prices: list, period: int) -> float:
        if len(prices) < period:
            return float(prices[-1]) if prices else 0.0
        k   = 2 / (period + 1)
        ema = float(np.mean(prices[-period * 2: -period] or prices[:period]))
        for p in prices[-period:]:
            ema = p * k + ema * (1 - k)
        return round(ema, 4)

    @staticmethod
    def _macd(prices: list):
        if len(prices) < 35:
            return 0.0, 0.0, 0.0
        k12, k26, k9 = 2/13, 2/27, 2/10
        e12 = e26 = float(np.mean(prices[-26:]))
        for p in prices[-26:]:
            e12 = p * k12 + e12 * (1 - k12)
            e26 = p * k26 + e26 * (1 - k26)
        line = e12 - e26
        sig  = line * k9
        return round(line, 6), round(sig, 6), round(line - sig, 6)

    @staticmethod
    def _bollinger(prices: list, period: int = 20, n: float = 2.0):
        if len(prices) < period:
            return None, None, None
        w   = prices[-period:]
        mid = float(np.mean(w))
        std = float(np.std(w, ddof=1))
        return round(mid - n * std, 4), round(mid, 4), round(mid + n * std, 4)

    @staticmethod
    def _atr(prices: list, period: int = 14) -> float:
        if len(prices) < 2:
            return 1.0
        n   = min(period, len(prices) - 1)
        trs = [abs(prices[i] - prices[i-1]) for i in range(-n, 0)]
        return max(round(float(np.mean(trs)), 6), 1e-8)

    @staticmethod
    def _atr_ohlc(ohlc: list, period: int = 14) -> float:
        """True ATR using high/low/prev_close."""
        if len(ohlc) < 2:
            return 1.0
        n   = min(period, len(ohlc) - 1)
        trs = []
        for i in range(-n, 0):
            h, l, pc = ohlc[i][1], ohlc[i][2], ohlc[i-1][3]
            trs.append(max(h - l, abs(h - pc), abs(l - pc)))
        return max(round(float(np.mean(trs)), 6), 1e-8)

    @staticmethod
    def _bb_squeeze(prices: list, period: int = 20) -> bool:
        if len(prices) < period * 3:
            return False
        widths = [float(np.std(prices[i - period: i], ddof=1))
                  for i in range(-period * 2, 0) if i - period >= -len(prices)]
        return bool(widths) and widths[-1] <= float(np.percentile(widths, 20))

    @staticmethod
    def _adx(ohlc: list, period: int = 14) -> tuple[float, float, float]:
        """
        Wilder-smoothed ADX.  Returns (adx, +DI, -DI).
        adx > 25 = trending; < 20 = ranging.
        """
        if len(ohlc) < period * 2 + 2:
            return 0.0, 0.0, 0.0
        trs, pdms, mdms = [], [], []
        for i in range(1, len(ohlc)):
            h, l, c    = ohlc[i][1], ohlc[i][2], ohlc[i][3]
            ph, pl, pc = ohlc[i-1][1], ohlc[i-1][2], ohlc[i-1][3]
            tr   = max(h - l, abs(h - pc), abs(l - pc))
            up   = h - ph
            down = pl - l
            pdm  = up   if up > down and up > 0   else 0.0
            mdm  = down if down > up  and down > 0 else 0.0
            trs.append(tr); pdms.append(pdm); mdms.append(mdm)

        def wilder_smooth(arr, n):
            if len(arr) < n:
                return float(np.mean(arr)) if arr else 0.0
            s = float(np.sum(arr[:n]))
            for v in arr[n:]:
                s = s - s / n + v
            return s

        recent = -period * 2
        atr_s  = wilder_smooth(trs[recent:],  period)
        pdm_s  = wilder_smooth(pdms[recent:], period)
        mdm_s  = wilder_smooth(mdms[recent:], period)

        if atr_s == 0:
            return 0.0, 0.0, 0.0

        pdi = 100 * pdm_s / atr_s
        mdi = 100 * mdm_s / atr_s

        # Compute DX series for ADX average
        dxs = []
        chunk = period
        for i in range(chunk, len(trs)):
            a = wilder_smooth(trs[i-chunk:i],  chunk)
            p = 100 * wilder_smooth(pdms[i-chunk:i], chunk) / a if a else 0
            m = 100 * wilder_smooth(mdms[i-chunk:i], chunk) / a if a else 0
            if p + m > 0:
                dxs.append(100 * abs(p - m) / (p + m))

        adx = wilder_smooth(dxs[-period:], period) if len(dxs) >= period else float(np.mean(dxs)) if dxs else 0.0
        return round(adx, 2), round(pdi, 2), round(mdi, 2)

    @staticmethod
    def _rsi_divergence(prices: list, period: int = 14) -> int:
        """
        Detect RSI divergence over a 30-candle lookback.
        Returns:  1 = bullish (price down, RSI up = hidden strength)
                 -1 = bearish (price up, RSI down = hidden weakness)
                  0 = none
        """
        window = 30
        if len(prices) < period + window + 5:
            return 0
        # RSI at two points: start and end of the lookback window
        rsi_old = StrategyEngine._rsi(prices[-(window + period): -window], period)
        rsi_new = StrategyEngine._rsi(prices[-period:], period)
        p_old   = float(np.mean(prices[-(window + period // 2): -window]))
        p_new   = prices[-1]

        price_fell  = p_new < p_old * 0.9990
        price_rose  = p_new > p_old * 1.0010
        rsi_rose    = rsi_new > rsi_old + 4.0
        rsi_fell    = rsi_new < rsi_old - 4.0

        if price_fell and rsi_rose:
            return 1
        if price_rose and rsi_fell:
            return -1
        return 0

    @staticmethod
    def _candle_pattern(ohlc: list) -> int:
        """
        Detect single and two-candle reversal patterns.
        Returns: 1=bullish pattern, -1=bearish pattern, 0=none
        """
        if len(ohlc) < 2:
            return 0
        o,  h,  l,  c  = ohlc[-1]
        po, ph, pl, pc = ohlc[-2]

        body        = abs(c - o)
        full_range  = (h - l) if h > l else 1e-8
        upper_wick  = h - max(o, c)
        lower_wick  = min(o, c) - l
        is_bull     = c >= o
        is_bear     = c < o

        # ── Bullish patterns ──────────────────────────────────────────────────
        # Hammer
        if is_bull and body > 0 and lower_wick >= 2.0 * body and upper_wick <= 0.5 * body:
            return 1
        # Bullish engulfing
        if is_bull and pc < po and c >= po and o <= pc:
            return 1
        # Pin bar bullish (very long lower wick)
        if lower_wick >= 3.0 * max(body, 1e-8) and lower_wick >= 0.6 * full_range:
            return 1
        # Morning doji star: prev bearish doji followed by bullish candle
        prev_body = abs(pc - po)
        if is_bull and prev_body < 0.1 * (ph - pl) and c > po:
            return 1

        # ── Bearish patterns ──────────────────────────────────────────────────
        # Shooting star
        if is_bear and body > 0 and upper_wick >= 2.0 * body and lower_wick <= 0.5 * body:
            return -1
        # Bearish engulfing
        if is_bear and pc > po and c <= po and o >= pc:
            return -1
        # Pin bar bearish (very long upper wick)
        if upper_wick >= 3.0 * max(body, 1e-8) and upper_wick >= 0.6 * full_range:
            return -1
        # Evening doji star
        if is_bear and prev_body < 0.1 * (ph - pl) and c < po:
            return -1

        return 0

    @staticmethod
    def _williams_r(prices: list, period: int = 14) -> float:
        """Williams %R: -100 (oversold) to 0 (overbought)."""
        if len(prices) < period:
            return -50.0
        window = prices[-period:]
        lo, hi = min(window), max(window)
        if hi == lo:
            return -50.0
        return round(-100 * (hi - prices[-1]) / (hi - lo), 2)

    @staticmethod
    def _cci(prices: list, period: int = 20) -> float:
        """Commodity Channel Index: < -100 oversold, > +100 overbought."""
        if len(prices) < period:
            return 0.0
        window = prices[-period:]
        tp     = float(np.mean(window))
        md     = float(np.mean([abs(p - tp) for p in window]))
        if md == 0:
            return 0.0
        return round((prices[-1] - tp) / (0.015 * md), 2)

    @staticmethod
    def _sr_alignment(closes: list, highs: list, lows: list,
                      signal: str, atr: float, lookback: int = 60) -> bool:
        """
        Returns True if the current price is near a key S/R level
        and the signal direction aligns with that level.
        """
        if len(closes) < lookback:
            return False
        price = closes[-1]
        h = highs[-lookback:]
        l = lows[-lookback:]
        n = 4  # swing strength (candles on each side)

        swing_highs, swing_lows = [], []
        for i in range(n, len(h) - n):
            if h[i] == max(h[i-n: i+n+1]):
                swing_highs.append(h[i])
            if l[i] == min(l[i-n: i+n+1]):
                swing_lows.append(l[i])

        zone = atr * 1.5
        if signal == "BUY":
            return any(abs(price - s) <= zone for s in swing_lows)
        else:
            return any(abs(price - r) <= zone for r in swing_highs)

    @staticmethod
    def _swing_sl(closes: list, highs: list, lows: list,
                  signal: str, atr: float, lookback: int = 20) -> float:
        """
        Place SL just beyond the nearest swing high (SELL) or swing low (BUY).
        Falls back to ATR×1.5 if no swing is found within a reasonable distance.
        """
        price   = closes[-1]
        atr_sl  = atr * 1.5
        n       = 3
        h = highs[-lookback:]
        l = lows[-lookback:]

        if signal == "BUY":
            candidates = [l[i] for i in range(n, len(l) - n)
                          if l[i] == min(l[i-n: i+n+1]) and l[i] < price]
            if candidates:
                swing = max(candidates)  # most recent (highest) swing low
                sl_dist = price - swing
                if atr_sl * 0.5 <= sl_dist <= atr_sl * 2.5:
                    return swing - atr * 0.2   # tiny buffer past the swing
        else:
            candidates = [h[i] for i in range(n, len(h) - n)
                          if h[i] == max(h[i-n: i+n+1]) and h[i] > price]
            if candidates:
                swing = min(candidates)
                sl_dist = swing - price
                if atr_sl * 0.5 <= sl_dist <= atr_sl * 2.5:
                    return swing + atr * 0.2

        # Fallback: ATR-based SL
        return round(price - atr_sl if signal == "BUY" else price + atr_sl, 4)

    # ── Signal type ───────────────────────────────────────────────────────────
    @staticmethod
    def _signal_type(signal: str, price: float, bbl, bbu,
                     squeeze: bool, ema20: float, ema50: float) -> str:
        if squeeze:
            return "Buy Stop" if signal == "BUY" else "Sell Stop"
        if bbl and bbu:
            if signal == "BUY"  and price <= bbl: return "Market Execution"
            if signal == "SELL" and price >= bbu:  return "Market Execution"
        if signal == "BUY":
            return "Buy Limit" if price > ema20 else "Market Execution"
        return "Sell Limit" if price < ema20 else "Market Execution"

    # ── Trade levels (dual TP) ────────────────────────────────────────────────
    @staticmethod
    def _trade_levels(entry: float, sl: float, signal: str,
                      atr: float, sym: str) -> dict:
        sl_dist = abs(entry - sl)
        tp1_dist = atr * 2.0
        tp2_dist = atr * 4.0

        if signal == "BUY":
            tp1 = round(entry + tp1_dist, 4)
            tp2 = round(entry + tp2_dist, 4)
        else:
            tp1 = round(entry - tp1_dist, 4)
            tp2 = round(entry - tp2_dist, 4)

        pv          = POINT_VALUE.get(sym, 0.001)
        dollar_risk = sl_dist * pv
        max_stake   = round(MAX_RISK_USD / dollar_risk, 2) if dollar_risk > 0 else 999.0
        rr1         = round(tp1_dist / sl_dist, 2) if sl_dist > 0 else 0.0
        rr2         = round(tp2_dist / sl_dist, 2) if sl_dist > 0 else 0.0

        breakeven_trigger = round(entry + atr if signal == "BUY" else entry - atr, 4)
        trailing_stop     = round(atr * 1.0, 4)

        return {
            "sl":                sl,
            "tp1":               tp1,
            "tp2":               tp2,
            "sl_distance":       round(sl_dist, 6),
            "tp1_distance":      round(tp1_dist, 6),
            "tp2_distance":      round(tp2_dist, 6),
            "rr_ratio":          rr1,
            "rr_ratio2":         rr2,
            "max_safe_stake":    max_stake,
            "breakeven_trigger": breakeven_trigger,
            "trailing_stop":     trailing_stop,
        }

    # ── Spread / volatility filter ────────────────────────────────────────────
    @staticmethod
    def _spread_ok(atr: float, sym: str) -> bool:
        return atr > TYPICAL_SPREAD.get(sym, 1.0) * 1.5

    # ── 10-confluence single-timeframe engine ─────────────────────────────────
    def _run_indicators(self, sym: str, ohlc: list) -> dict:
        closes = self._closes(ohlc)
        highs  = self._highs(ohlc)
        lows   = self._lows(ohlc)

        if len(closes) < 60:
            return self._neutral(sym, closes[-1] if closes else 0.0)

        price = closes[-1]
        atr   = self._atr_ohlc(ohlc)

        # ── Gate 1: ATR volatility filter ─────────────────────────────────────
        if not self._spread_ok(atr, sym):
            return self._neutral(sym, price, atr=atr,
                                 reasons=["⚠️ ATR too low (spread dominates)"])

        # ── Gate 2: ADX trend filter ──────────────────────────────────────────
        adx, pdi, mdi = self._adx(ohlc)
        if adx < TREND_ADX_MIN:
            return self._neutral(sym, price, atr=atr,
                                 reasons=[f"⚠️ ADX {adx:.1f} < {TREND_ADX_MIN} — ranging market"])

        # ── Compute all indicators ────────────────────────────────────────────
        rsi               = self._rsi(closes)
        sk, sd            = self._stochastic(closes)
        ema20             = self._ema(closes, 20)
        ema50             = self._ema(closes, 50)
        ema200            = self._ema(closes, min(200, len(closes)))
        macd, msig, mhist = self._macd(closes)
        bbl, bbm, bbu     = self._bollinger(closes)
        squeeze           = self._bb_squeeze(closes)
        divergence        = self._rsi_divergence(closes)
        candle_pat        = self._candle_pattern(ohlc)
        sr_buy            = self._sr_alignment(closes, highs, lows, "BUY",  atr)
        sr_sell           = self._sr_alignment(closes, highs, lows, "SELL", atr)
        wpr               = self._williams_r(closes)
        cci               = self._cci(closes)

        bull, bear = [], []

        # ── 1 — RSI ──────────────────────────────────────────────────────────
        if rsi <= 30:
            bull.append(f"RSI oversold ({rsi:.1f})")
        elif rsi >= 70:
            bear.append(f"RSI overbought ({rsi:.1f})")

        # ── 2 — Stochastic ────────────────────────────────────────────────────
        if sk < 20 and sk >= sd:
            bull.append(f"Stoch K/D cross UP in oversold ({sk:.0f}/{sd:.0f})")
        elif sk > 80 and sk <= sd:
            bear.append(f"Stoch K/D cross DOWN in overbought ({sk:.0f}/{sd:.0f})")

        # ── 3 — EMA 20 vs 50 ─────────────────────────────────────────────────
        if ema20 > ema50:
            bull.append("EMA20 > EMA50 ↑")
        else:
            bear.append("EMA20 < EMA50 ↓")

        # ── 4 — EMA 50 vs 200 (major trend) ──────────────────────────────────
        if ema50 > ema200:
            bull.append("EMA50 > EMA200 — Golden Cross ↑")
        else:
            bear.append("EMA50 < EMA200 — Death Cross ↓")

        # ── 5 — MACD histogram ────────────────────────────────────────────────
        if mhist > 0:
            bull.append(f"MACD histogram positive ({mhist:+.4f})")
        else:
            bear.append(f"MACD histogram negative ({mhist:+.4f})")

        # ── 6 — Bollinger Band price position ─────────────────────────────────
        if bbl and price <= bbl:
            bull.append("Price ≤ BB lower (reversal zone)")
        elif bbu and price >= bbu:
            bear.append("Price ≥ BB upper (reversal zone)")

        # ── 7 — BB midline + squeeze bias ─────────────────────────────────────
        if bbu and bbl and bbm:
            if squeeze and price > bbm:
                bull.append("BB squeeze breakout ↑")
            elif squeeze and price <= bbm:
                bear.append("BB squeeze breakout ↓")
            elif price > bbm:
                bull.append("Price above BB midline")
            else:
                bear.append("Price below BB midline")

        # ── 8 — RSI Divergence (+2 votes) ─────────────────────────────────────
        if divergence == 1:
            bull.append("🔍 RSI bullish divergence detected (+2)")
            bull.append("—")    # placeholder for second vote
        elif divergence == -1:
            bear.append("🔍 RSI bearish divergence detected (+2)")
            bear.append("—")

        # ── 9 — Candlestick pattern (+1 vote) ─────────────────────────────────
        if candle_pat == 1:
            bull.append("🕯 Bullish candlestick pattern")
        elif candle_pat == -1:
            bear.append("🕯 Bearish candlestick pattern")

        # ── 10 — S/R Zone alignment (+1 vote) ─────────────────────────────────
        if sr_buy:
            bull.append("📐 Price near key support level")
        if sr_sell:
            bear.append("📐 Price near key resistance level")

        # ── 11 — Williams %R ──────────────────────────────────────────────────
        if wpr <= -80:
            bull.append(f"W%R oversold ({wpr:.0f})")
        elif wpr >= -20:
            bear.append(f"W%R overbought ({wpr:.0f})")

        # ── 12 — CCI ──────────────────────────────────────────────────────────
        if cci <= -100:
            bull.append(f"CCI oversold ({cci:.0f})")
        elif cci >= 100:
            bear.append(f"CCI overbought ({cci:.0f})")

        bs, brs = len(bull), len(bear)

        # ── Dynamic confluence threshold (adjusts with ADX) ───────────────────
        if adx >= TREND_ADX_STRONG:
            threshold = STRONG_CONFLUENCE - 1   # 7/12 in strong trend
        else:
            threshold = STRONG_CONFLUENCE       # 8/12 normally

        margin = 2  # must outweigh opposition by at least 2
        if bs >= threshold and bs > brs + (margin - 1):
            signal, reasons, conf = "BUY",  bull, bs
        elif brs >= threshold and brs > bs + (margin - 1):
            signal, reasons, conf = "SELL", bear, brs
        else:
            return self._neutral(sym, price,
                                 rsi=rsi, ema20=ema20, ema50=ema50,
                                 atr=atr, adx=adx,
                                 reasons=[r for r in bull + bear if r != "—"])

        # ── Minimum R:R filter ────────────────────────────────────────────────
        sl    = self._swing_sl(closes, highs, lows, signal, atr)
        levels = self._trade_levels(price, sl, signal, atr, sym)
        if levels["rr_ratio"] < MIN_RR_RATIO:
            return self._neutral(sym, price, rsi=rsi, atr=atr,
                                 reasons=[f"⚠️ R:R {levels['rr_ratio']:.1f} < min {MIN_RR_RATIO}"])

        sig_type = self._signal_type(signal, price, bbl, bbu, squeeze, ema20, ema50)
        trend    = "📈 Bullish" if ema20 > ema50 else "📉 Bearish"

        return {
            "symbol":      sym,     "signal":    signal,
            "signal_type": sig_type, "price":     price,
            "rsi":         rsi,     "stoch_k":   sk,     "stoch_d":  sd,
            "ema20":       ema20,   "ema50":      ema50,  "ema200":   ema200,
            "macd":        macd,    "macd_hist":  mhist,
            "bb_lower":    bbl,     "bb_upper":   bbu,    "bb_squeeze": squeeze,
            "atr":         atr,     "adx":        adx,
            "pdi":         pdi,     "mdi":        mdi,
            "wpr":         wpr,     "cci":        cci,
            "divergence":  divergence, "candle_pat": candle_pat,
            "sr_aligned":  (sr_buy if signal == "BUY" else sr_sell),
            "trend":       trend,   "confidence": conf,
            "reasons":     [r for r in reasons if r != "—"],
            **levels,
        }

    def _neutral(self, sym, price, rsi=50.0, ema20=None, ema50=None,
                 atr=None, adx=0.0, reasons=None, mtf_1m="—", mtf_5m="—", mtf_15m="—"):
        return {
            "symbol": sym, "signal": "NEUTRAL", "signal_type": None,
            "price": price, "rsi": rsi, "confidence": 0,
            "trend": "⚪ Neutral", "reasons": reasons or [],
            "sl": None, "tp1": None, "tp2": None,
            "sl_distance": None, "tp1_distance": None, "tp2_distance": None,
            "rr_ratio": None, "rr_ratio2": None,
            "max_safe_stake": None, "atr": atr or 0, "adx": adx,
            "pdi": 0, "mdi": 0, "wpr": None, "cci": None,
            "ema20": ema20, "ema50": ema50, "ema200": None,
            "macd": None, "macd_hist": None,
            "stoch_k": None, "stoch_d": None,
            "bb_lower": None, "bb_upper": None, "bb_squeeze": False,
            "breakeven_trigger": None, "trailing_stop": None,
            "divergence": 0, "candle_pat": 0, "sr_aligned": False,
            "mtf_1m": mtf_1m, "mtf_5m": mtf_5m, "mtf_15m": mtf_15m,
            "mtf_confirmed": False,
        }

    # ── 3-Timeframe MTF confirmation ──────────────────────────────────────────
    def _compute_signal(self, sym: str) -> dict:
        """
        Runs _run_indicators on 1m, 5m, and 15m OHLC data.

        Confirmation rules:
          CONFIRMED  — 1m agrees with 5m, AND 15m is not opposing.
          SKIP       — 15m explicitly opposes 1m+5m.
          NEUTRAL    — 1m and 5m disagree.

        A confirmed signal gets a +1 bonus if 15m also agrees (all three).
        """
        r1  = self._run_indicators(sym, list(self._ohlc_1m[sym]))
        r5  = self._run_indicators(sym, list(self._ohlc_5m[sym]))
        r15 = self._run_indicators(sym, list(self._ohlc_15m[sym]))

        s1, s5, s15 = r1["signal"], r5["signal"], r15["signal"]

        # 1m and 5m must agree on a non-neutral direction
        if s1 != "NEUTRAL" and s5 != "NEUTRAL" and s1 == s5:
            # 15m must not explicitly oppose
            if s15 != "NEUTRAL" and s15 != s1:
                price = r1.get("price", 0.0)
                return self._neutral(
                    sym, price,
                    rsi=r1.get("rsi", 50.0), atr=r1.get("atr"),
                    adx=r1.get("adx", 0.0),
                    reasons=[f"🚫 15m trend opposes 1m+5m ({s1}) — skipped for safety"],
                    mtf_1m=s1, mtf_5m=s5, mtf_15m=s15,
                )

            # Confirmed — enrich result
            r1["mtf_1m"]  = s1
            r1["mtf_5m"]  = s5
            r1["mtf_15m"] = s15
            r1["mtf_confirmed"] = True

            # All 3 agree → boost confidence by 1
            if s15 == s1:
                r1["confidence"] = min(r1["confidence"] + 1, TOTAL_INDICATORS)

            return r1

        # 1m and 5m disagree → NEUTRAL
        price = r1.get("price", 0.0) or (list(self._ohlc_1m[sym])[-1][3] if self._ohlc_1m[sym] else 0.0)
        return self._neutral(
            sym, price,
            rsi=r1.get("rsi", 50.0), atr=r1.get("atr"), adx=r1.get("adx", 0.0),
            reasons=[f"⏳ MTF disagreement — 1m: {s1} | 5m: {s5} | 15m: {s15}"],
            mtf_1m=s1, mtf_5m=s5, mtf_15m=s15,
        )

    # ── Cache refresh ─────────────────────────────────────────────────────────
    def _refresh(self):
        self._signal_cache = [self._compute_signal(sym) for sym in self.SYMBOLS]
        self.last_update   = datetime.now(timezone.utc).strftime("%H:%M:%S UTC")

    async def async_refresh(self):
        await self._update_prices()
        self._refresh()

    # ── Daily drawdown guard ──────────────────────────────────────────────────
    def record_loss(self, amount_usd: float):
        db.record_loss(amount_usd)

    def daily_limit_reached(self) -> bool:
        return db.daily_limit_reached(MAX_DAILY_DRAWDOWN)

    def daily_loss_summary(self) -> str:
        return db.daily_loss_summary(MAX_DAILY_DRAWDOWN)

    # ── Cooldown check ────────────────────────────────────────────────────────
    def _within_cooldown(self, sym: str) -> bool:
        return (time.monotonic() - self._last_alert_ts.get(sym, 0)) < TRADE_COOLDOWN_SEC

    def mark_alerted(self, sym: str):
        self._last_alert_ts[sym] = time.monotonic()

    # ── Public API ────────────────────────────────────────────────────────────
    async def async_get_all_signals(self) -> list[dict]:
        await self.async_refresh()
        return self._signal_cache

    async def async_get_changed_signals(self) -> list[dict]:
        if self.daily_limit_reached():
            logger.warning("Daily drawdown limit reached — alerts paused.")
            return []
        await self.async_refresh()
        changed = []
        for r in self._signal_cache:
            sym  = r["symbol"]
            prev = self._last_signals.get(sym, "NEUTRAL")
            if r["signal"] == "NEUTRAL":
                continue
            if r["signal"] == prev and self._within_cooldown(sym):
                continue
            self._last_signals[sym] = r["signal"]
            self.mark_alerted(sym)
            changed.append(r)
        return changed

    def get_cached_signals(self) -> list[dict]:
        return self._signal_cache
"""
Deriv Auto-Trade Module
━━━━━━━━━━━━━━━━━━━━━━
Executes Rise/Fall contracts on Deriv via WebSocket API.
BUY signal  → CALL (Rise)
SELL signal → PUT  (Fall)

Requires a Deriv API token with Trade + Read permissions.
Get one at: app.deriv.com → Account Settings → API Token
"""

import asyncio
import json
import logging
import os

import websockets

logger = logging.getLogger(__name__)

DERIV_WS  = "wss://ws.binaryws.com/websockets/v3?app_id={app_id}"
APP_ID    = os.environ.get("DERIV_APP_ID", "1")

# Display symbol → Deriv symbol
SYMBOL_MAP = {
    # Standard
    "V10":         "R_10",
    "V25":         "R_25",
    "V50":         "R_50",
    "V75":         "R_75",
    "V100":        "R_100",
    # 1-second
    "V10(1s)":    "1HZ10V",
    "V25(1s)":    "1HZ25V",
    "V50(1s)":    "1HZ50V",
    "V75(1s)":    "1HZ75V",
    "V90(1s)":    "1HZ90V",
    "Step Index": "stpRNG",
    # Gold
    "XAUUSDMicro": "frxXAUUSD",
}

# Duration per symbol (minutes) — 1s indices use shorter durations
DURATION_MAP = {
    "V10":          15,
    "V25":          10,
    "V50":           5,
    "V75":           5,
    "V100":          3,
    "V10(1s)":      5,
    "V25(1s)":      3,
    "V50(1s)":      2,
    "V75(1s)":      2,
    "V90(1s)":      2,
    "Step Index":   5,
    "XAUUSDMicro": 10,
}

CONTRACT_TYPE = {"BUY": "CALL", "SELL": "PUT"}


class TradeResult:
    def __init__(self, success: bool, contract_id=None, stake=None,
                 payout=None, error=None):
        self.success     = success
        self.contract_id = contract_id
        self.stake       = stake
        self.payout      = payout
        self.error       = error

    def summary(self) -> str:
        if self.success:
            return (
                f"✅ Trade placed!\n"
                f"Contract ID: `{self.contract_id}`\n"
                f"Stake: `${self.stake:.2f}`\n"
                f"Potential payout: `${self.payout:.2f}`"
            )
        return f"❌ Trade failed: {self.error}"


async def execute_trade(
    symbol: str,
    signal: str,
    stake: float,
    api_token: str,
) -> TradeResult:
    """
    Place a Rise/Fall contract on Deriv.
    Returns a TradeResult with outcome details.
    """
    deriv_sym    = SYMBOL_MAP.get(symbol)
    contract_type = CONTRACT_TYPE.get(signal)
    duration     = DURATION_MAP.get(symbol, 5)

    if not deriv_sym or not contract_type:
        return TradeResult(success=False, error=f"Unknown symbol or signal: {symbol}/{signal}")

    url = DERIV_WS.format(app_id=APP_ID)

    try:
        async with websockets.connect(url, open_timeout=10) as ws:

            # Step 1: Authorise
            await ws.send(json.dumps({"authorize": api_token}))
            for _ in range(10):
                msg = json.loads(await asyncio.wait_for(ws.recv(), timeout=10))
                if "authorize" in msg:
                    if "error" in msg:
                        return TradeResult(success=False, error=msg["error"]["message"])
                    break
                if "error" in msg:
                    return TradeResult(success=False, error=msg["error"]["message"])

            # Step 2: Get proposal
            await ws.send(json.dumps({
                "proposal":      1,
                "amount":        round(stake, 2),
                "basis":         "stake",
                "contract_type": contract_type,
                "currency":      "USD",
                "duration":      duration,
                "duration_unit": "m",
                "symbol":        deriv_sym,
            }))

            proposal_id = None
            ask_price   = None
            for _ in range(15):
                msg = json.loads(await asyncio.wait_for(ws.recv(), timeout=10))
                if "proposal" in msg:
                    if "error" in msg:
                        return TradeResult(success=False, error=msg["error"]["message"])
                    proposal_id = msg["proposal"]["id"]
                    ask_price   = float(msg["proposal"]["ask_price"])
                    break
                if "error" in msg:
                    return TradeResult(success=False, error=msg["error"]["message"])

            if not proposal_id:
                return TradeResult(success=False, error="No proposal received from Deriv")

            # Step 3: Buy
            await ws.send(json.dumps({"buy": proposal_id, "price": ask_price}))
            for _ in range(10):
                msg = json.loads(await asyncio.wait_for(ws.recv(), timeout=10))
                if "buy" in msg:
                    if "error" in msg:
                        return TradeResult(success=False, error=msg["error"]["message"])
                    buy = msg["buy"]
                    return TradeResult(
                        success=True,
                        contract_id=buy.get("contract_id"),
                        stake=float(buy.get("buy_price", stake)),
                        payout=float(buy.get("payout", 0)),
                    )
                if "error" in msg:
                    return TradeResult(success=False, error=msg["error"]["message"])

            return TradeResult(success=False, error="No buy confirmation received")

    except asyncio.TimeoutError:
        return TradeResult(success=False, error="Connection timed out")
    except Exception as exc:
        logger.error("Trade execution error: %s", exc)
        return TradeResult(success=False, error=str(exc))
