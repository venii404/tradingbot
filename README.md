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