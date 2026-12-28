# Pine Script built-ins of the FMZ Pine engine (generated from the compiler's table)

Every built-in the platform knows, with its parameters in order. A name that is not here is a compile error. Behaviour follows TradingView; what differs is in `references/pine.md`.

## General

Variables: `open`, `high`, `low`, `close`, `volume`, `time`, `time_close`, `hl2`, `hlc3`, `hlcc4`, `ohlc4`, `bar_index`, `last_bar_index`, `last_bar_time`, `timenow`, `year`, `month`, `weekofyear`, `dayofmonth`, `dayofweek`, `hour`, `minute`, `second`, `time_tradingday`

- `strategy(title, shorttitle, overlay, format, precision, scale, pyramiding, calc_on_order_fills, calc_on_every_tick, max_bars_back, backtest_fill_limits_assumption, default_qty_type, default_qty_value, initial_capital, currency, slippage, commission_type, commission_value, process_orders_on_close, close_entries_rule, margin_long, margin_short, explicit_plot_zorder, max_lines_count, max_labels_count, max_boxes_count, calc_bars_count, risk_free_rate, use_bar_magnifier, fill_orders_on_standard_ohlc, max_polylines_count, dynamic_requests, behind_chart, linktoseries, resolution)`
- `indicator(title, shorttitle, overlay, format, precision, scale, max_bars_back, timeframe, timeframe_gaps, explicit_plot_zorder, max_lines_count, max_labels_count, max_boxes_count, calc_bars_count, max_polylines_count, dynamic_requests, behind_chart)`
- `study(title, shorttitle, overlay, format, precision, scale, max_bars_back, max_lines_count, max_labels_count, resolution, resolution_gaps, max_boxes_count, explicit_plot_zorder, linktoseries, timeframe)`
- `library(title, overlay, dynamic_requests)`
- `max_bars_back(var, num)`
- `input(defval, title, type, minval, maxval, confirm, step, options, tooltip, inline, group, display, active)`
- `na(x)`
- `fixnan(source)`
- `nz(source, replacement)`
- `int(x)`
- `float(x)`
- `bool(x)`
- `string(x)`
- `iff(condition, then, _else)`
- `offset(source, offset)`
- `color(x, transp)`
- `plot(series, title, color, linewidth, style, trackprice, histbase, offset, join, editable, show_last, display, format, precision, force_overlay, linestyle, overlay, transp)`
- `plotshape(series, title, style, location, color, offset, text, textcolor, editable, size, show_last, display, format, precision, force_overlay, overlay, transp)`
- `plotchar(series, title, char, location, color, offset, text, textcolor, editable, size, show_last, display, format, precision, force_overlay, overlay, transp)`
- `plotarrow(series, title, colorup, colordown, offset, minheight, maxheight, editable, show_last, display, format, precision, force_overlay, overlay, transp)`
- `plotcandle(open, high, low, close, title, color, wickcolor, editable, show_last, bordercolor, display, format, precision, force_overlay, overlay)`
- `plotbar(open, high, low, close, title, color, editable, show_last, display, format, precision, force_overlay, overlay)`
- `hline(price, title, color, linestyle, linewidth, editable, display, overlay)`
- `bgcolor(color, offset, editable, show_last, title, display, force_overlay, overlay, transp)`
- `barcolor(color, offset, editable, show_last, title, display)`
- `fill(plot1, plot2, color, title, editable, show_last, fillgaps, display, transp)`
- `line(x)`
- `label(x)`
- `box(x)`
- `linefill(x)`
- `polyline(x)`
- `table(x)`
- `year(time, timezone)`
- `month(time, timezone)`
- `weekofyear(time, timezone)`
- `dayofmonth(time, timezone)`
- `dayofweek(time, timezone)`
- `hour(time, timezone)`
- `minute(time, timezone)`
- `second(time, timezone)`
- `time(timeframe, session, timezone, bars_back)`
- `time_close(timeframe, session, timezone, bars_back)`
- `timestamp(...)`
- `alert(message, freq)`
- `alertcondition(condition, title, message)`

## array.*

- `array.new(size, initial_value)`
- `array.new_bool(size, initial_value)`
- `array.new_box(size, initial_value)`
- `array.new_color(size, initial_value)`
- `array.new_float(size, initial_value)`
- `array.new_int(size, initial_value)`
- `array.new_label(size, initial_value)`
- `array.new_line(size, initial_value)`
- `array.new_linefill(size, initial_value)`
- `array.new_string(size, initial_value)`
- `array.new_table(size, initial_value)`
- `array.from(...)`
- `array.abs(id)`
- `array.avg(id)`
- `array.binary_search(id, val)`
- `array.binary_search_leftmost(id, val)`
- `array.binary_search_rightmost(id, val)`
- `array.clear(id)`
- `array.concat(id1, id2)`
- `array.copy(id)`
- `array.covariance(id1, id2, biased)`
- `array.every(id)`
- `array.fill(id, value, index_from, index_to)`
- `array.first(id)`
- `array.get(id, index)`
- `array.includes(id, value)`
- `array.indexof(id, value)`
- `array.insert(id, index, value)`
- `array.join(id, separator)`
- `array.last(id)`
- `array.lastindexof(id, value)`
- `array.max(id, nth)`
- `array.median(id)`
- `array.min(id, nth)`
- `array.mode(id)`
- `array.percentile_linear_interpolation(id, percentage)`
- `array.percentile_nearest_rank(id, percentage)`
- `array.percentrank(id, index)`
- `array.pop(id)`
- `array.push(id, value)`
- `array.range(id)`
- `array.remove(id, index)`
- `array.reverse(id)`
- `array.set(id, index, value)`
- `array.shift(id)`
- `array.size(id)`
- `array.slice(id, index_from, index_to)`
- `array.some(id)`
- `array.sort(id, order)`
- `array.sort_indices(id, order)`
- `array.standardize(id)`
- `array.stdev(id, biased)`
- `array.sum(id)`
- `array.unshift(id, value)`
- `array.variance(id, biased)`

## barstate.*

Variables: `barstate.isnew`, `barstate.isfirst`, `barstate.islast`, `barstate.ishistory`, `barstate.isconfirmed`, `barstate.isrealtime`, `barstate.islastconfirmedhistory`, `barstate.time`

## box.*

Variables: `box.all`

- `box.new(left, top, right, bottom, border_color, border_width, border_style, extend, xloc, bgcolor, text, text_size, text_color, text_halign, text_valign, text_wrap, text_font_family, force_overlay, text_formatting)`
- `box.copy(id)`
- `box.delete(id)`
- `box.get_bottom(id)`
- `box.get_left(id)`
- `box.get_right(id)`
- `box.get_top(id)`
- `box.set_bgcolor(id, color)`
- `box.set_border_color(id, color)`
- `box.set_border_style(id, style)`
- `box.set_border_width(id, width)`
- `box.set_bottom(id, bottom)`
- `box.set_bottom_right_point(id, point)`
- `box.set_extend(id, extend)`
- `box.set_left(id, left)`
- `box.set_lefttop(id, left, top)`
- `box.set_right(id, right)`
- `box.set_rightbottom(id, right, bottom)`
- `box.set_text(id, text)`
- `box.set_text_color(id, text_color)`
- `box.set_text_font_family(id, text_font_family)`
- `box.set_text_formatting(id, text_formatting)`
- `box.set_text_halign(id, text_halign)`
- `box.set_text_size(id, text_size)`
- `box.set_text_valign(id, text_valign)`
- `box.set_text_wrap(id, text_wrap)`
- `box.set_top(id, top)`
- `box.set_top_left_point(id, point)`
- `box.set_xloc(id, left, right, xloc)`

## chart.*

Variables: `chart.fg_color`, `chart.bg_color`, `chart.left_visible_bar_time`, `chart.right_visible_bar_time`, `chart.is_standard`, `chart.is_heikinashi`, `chart.is_renko`, `chart.is_kagi`, `chart.is_linebreak`, `chart.is_pnf`, `chart.is_range`

- `chart.point.new(time, index, price)`
- `chart.point.from_index(index, price)`
- `chart.point.from_time(time, price)`
- `chart.point.now(price)`
- `chart.point.copy(id)`

## color.*

- `color.new(color, transp)`
- `color.rgb(red, green, blue, transp)`
- `color.r(color)`
- `color.g(color)`
- `color.b(color)`
- `color.t(color)`
- `color.from_gradient(value, bottom_value, top_value, bottom_color, top_color)`

## input.* (robot parameters)

- `input.int(defval, title, minval, maxval, step, tooltip, inline, group, confirm, display, options, active)`
- `input.float(defval, title, minval, maxval, step, tooltip, inline, group, confirm, display, options, active)`
- `input.bool(defval, title, tooltip, inline, group, confirm, display, active)`
- `input.string(defval, title, options, tooltip, inline, group, confirm, display, active)`
- `input.source(defval, title, tooltip, inline, group, display, active, confirm)`
- `input.color(defval, title, tooltip, inline, group, confirm, display, active)`
- `input.timeframe(defval, title, options, tooltip, inline, group, confirm, display, active)`
- `input.session(defval, title, options, tooltip, inline, group, confirm, display, active)`
- `input.symbol(defval, title, tooltip, inline, group, confirm, display, active)`
- `input.time(defval, title, tooltip, inline, group, confirm, display, active)`
- `input.price(defval, title, tooltip, inline, group, confirm, display, active)`
- `input.text_area(defval, title, tooltip, group, confirm, display, active, inline)`
- `input.enum(defval, title, options, tooltip, inline, group, confirm, display, active)`

## label.*

Variables: `label.all`

- `label.new(x, y, text, xloc, yloc, color, style, textcolor, size, textalign, tooltip, text_font_family, force_overlay, text_formatting)`
- `label.copy(id)`
- `label.delete(id)`
- `label.get_text(id)`
- `label.get_x(id)`
- `label.get_y(id)`
- `label.set_color(id, color)`
- `label.set_point(id, point)`
- `label.set_size(id, size)`
- `label.set_style(id, style)`
- `label.set_text(id, text)`
- `label.set_text_font_family(id, text_font_family)`
- `label.set_text_formatting(id, text_formatting)`
- `label.set_textalign(id, textalign)`
- `label.set_textcolor(id, textcolor)`
- `label.set_tooltip(id, tooltip)`
- `label.set_x(id, x)`
- `label.set_xloc(id, x, xloc)`
- `label.set_xy(id, x, y)`
- `label.set_y(id, y)`
- `label.set_yloc(id, yloc)`

## line.*

Variables: `line.all`

- `line.new(x1, y1, x2, y2, xloc, extend, color, style, width, force_overlay)`
- `line.copy(id)`
- `line.delete(id)`
- `line.get_price(id, x)`
- `line.get_x1(id)`
- `line.get_x2(id)`
- `line.get_y1(id)`
- `line.get_y2(id)`
- `line.set_color(id, color)`
- `line.set_extend(id, extend)`
- `line.set_first_point(id, point)`
- `line.set_second_point(id, point)`
- `line.set_style(id, style)`
- `line.set_width(id, width)`
- `line.set_x1(id, x)`
- `line.set_x2(id, x)`
- `line.set_xloc(id, x1, x2, xloc)`
- `line.set_xy1(id, x, y)`
- `line.set_xy2(id, x, y)`
- `line.set_y1(id, y)`
- `line.set_y2(id, y)`

## linefill.*

Variables: `linefill.all`

- `linefill.new(line1, line2, color)`
- `linefill.delete(id)`
- `linefill.get_line1(id)`
- `linefill.get_line2(id)`
- `linefill.set_color(id, color)`

## log.*

- `log.info(formatString, ...)`
- `log.warning(formatString, ...)`
- `log.error(formatString, ...)`

## map.*

- `map.new()`
- `map.clear(id)`
- `map.contains(id, key)`
- `map.copy(id)`
- `map.get(id, key)`
- `map.keys(id)`
- `map.put(id, key, value)`
- `map.put_all(id, id2)`
- `map.remove(id, key)`
- `map.size(id)`
- `map.values(id)`

## math.*

- `math.abs(number)`
- `math.acos(angle)`
- `math.asin(angle)`
- `math.atan(angle)`
- `math.avg(...)`
- `math.ceil(number)`
- `math.cos(angle)`
- `math.exp(number)`
- `math.floor(number)`
- `math.log(number)`
- `math.log10(number)`
- `math.max(...)`
- `math.min(...)`
- `math.pow(base, exponent)`
- `math.random(min, max, seed)`
- `math.round(number, precision)`
- `math.round_to_mintick(number)`
- `math.sign(number)`
- `math.sin(angle)`
- `math.sqrt(number)`
- `math.sum(source, length)`
- `math.tan(angle)`
- `math.todegrees(radians)`
- `math.toradians(degrees)`

## matrix.*

- `matrix.new(rows, columns, initial_value)`
- `matrix.add_col(id, column, array_id)`
- `matrix.add_row(id, row, array_id)`
- `matrix.avg(id)`
- `matrix.col(id, column)`
- `matrix.columns(id)`
- `matrix.concat(id1, id2)`
- `matrix.copy(id)`
- `matrix.det(id)`
- `matrix.diff(id1, id2)`
- `matrix.elements_count(id)`
- `matrix.fill(id, value, from_row, to_row, from_column, to_column)`
- `matrix.get(id, row, column)`
- `matrix.eigenvalues(id)`
- `matrix.eigenvectors(id)`
- `matrix.inv(id)`
- `matrix.is_antidiagonal(id)`
- `matrix.is_antisymmetric(id)`
- `matrix.is_binary(id)`
- `matrix.is_diagonal(id)`
- `matrix.is_identity(id)`
- `matrix.is_square(id)`
- `matrix.is_stochastic(id)`
- `matrix.is_symmetric(id)`
- `matrix.is_triangular(id)`
- `matrix.is_zero(id)`
- `matrix.kron(id1, id2)`
- `matrix.max(id)`
- `matrix.median(id)`
- `matrix.min(id)`
- `matrix.mode(id)`
- `matrix.mult(id1, id2)`
- `matrix.pinv(id)`
- `matrix.pow(id, power)`
- `matrix.rank(id)`
- `matrix.remove_col(id, column)`
- `matrix.remove_row(id, row)`
- `matrix.reshape(id, rows, columns)`
- `matrix.reverse(id)`
- `matrix.row(id, row)`
- `matrix.rows(id)`
- `matrix.set(id, row, column, value)`
- `matrix.sort(id, column, order)`
- `matrix.submatrix(id, from_row, to_row, from_column, to_column)`
- `matrix.sum(id1, id2)`
- `matrix.swap_columns(id, column1, column2)`
- `matrix.swap_rows(id, row1, row2)`
- `matrix.trace(id)`
- `matrix.transpose(id)`

## polyline.*

Variables: `polyline.all`

- `polyline.new(points, curved, closed, xloc, line_color, fill_color, line_style, line_width, force_overlay)`
- `polyline.delete(id)`

## request.* (other data)

- `request.security(symbol, timeframe, expression, gaps, lookahead, ignore_invalid_symbol, currency, calc_bars_count)`
- `request.security_lower_tf(symbol, timeframe, expression, ignore_invalid_symbol, currency, ignore_invalid_timeframe, calc_bars_count)`
- `request.data(uri, expression)`

## runtime.*

- `runtime.debug(...)`
- `runtime.log(...)`
- `runtime.error(message)`

## session.*

Variables: `session.ismarket`, `session.ispremarket`, `session.ispostmarket`, `session.isfirstbar`, `session.islastbar`, `session.isfirstbar_regular`, `session.islastbar_regular`

## str.*

- `str.contains(source, str)`
- `str.endswith(source, str)`
- `str.format(formatString, ...)`
- `str.format_time(time, format, timezone)`
- `str.length(string)`
- `str.lower(source)`
- `str.match(source, regex)`
- `str.pos(source, str)`
- `str.repeat(source, repeat, separator)`
- `str.replace(source, target, replacement, occurrence)`
- `str.replace_all(source, target, replacement)`
- `str.split(string, separator)`
- `str.startswith(source, str)`
- `str.substring(source, begin_pos, end_pos)`
- `str.tonumber(string)`
- `str.tostring(value, format)`
- `str.trim(source)`
- `str.upper(source)`

## strategy.* (orders, position, risk)

Variables: `strategy.position_size`, `strategy.position_avg_price`, `strategy.opentrades`, `strategy.closedtrades`, `strategy.netprofit`, `strategy.grossprofit`, `strategy.grossloss`, `strategy.openprofit`, `strategy.wintrades`, `strategy.losstrades`, `strategy.eventrades`, `strategy.max_drawdown`, `strategy.max_runup`, `strategy.equity`, `strategy.initial_capital`, `strategy.netprofit_percent`, `strategy.openprofit_percent`, `strategy.grossprofit_percent`, `strategy.grossloss_percent`, `strategy.max_runup_percent`, `strategy.max_drawdown_percent`, `strategy.position_entry_name`, `strategy.avg_trade`, `strategy.avg_winning_trade`, `strategy.avg_losing_trade`, `strategy.avg_trade_percent`, `strategy.avg_winning_trade_percent`, `strategy.avg_losing_trade_percent`, `strategy.max_contracts_held_all`, `strategy.max_contracts_held_long`, `strategy.max_contracts_held_short`, `strategy.account_currency`, `strategy.margin_liquidation_price`

- `strategy.entry(id, direction, qty, limit, stop, oca_name, oca_type, comment, when, alert_message, disable_alert)`
- `strategy.order(id, direction, qty, limit, stop, oca_name, oca_type, comment, when, alert_message, disable_alert)`
- `strategy.exit(id, from_entry, qty, qty_percent, profit, limit, loss, stop, trail_price, trail_points, trail_offset, oca_name, comment, when, alert_message, comment_profit, comment_loss, comment_trailing, alert_profit, alert_loss, alert_trailing, disable_alert)`
- `strategy.close(id, when, comment, qty, qty_percent, alert_message, immediately, disable_alert)`
- `strategy.close_all(when, comment, alert_message, immediately, disable_alert)`
- `strategy.cancel(id, when)`
- `strategy.cancel_all(when)`
- `strategy.risk.allow_entry_in(value)`
- `strategy.risk.max_position_size(contracts)`
- `strategy.risk.max_drawdown(value, type, alert_message)`
- `strategy.risk.max_intraday_loss(value, type, alert_message)`
- `strategy.risk.max_intraday_filled_orders(count, alert_message)`
- `strategy.risk.max_cons_loss_days(count, alert_message)`
- `strategy.convert_to_account(value)`
- `strategy.convert_to_symbol(value)`
- `strategy.default_entry_qty(fill_price)`
- `strategy.opentrades.entry_bar_index(trade_num)`
- `strategy.opentrades.entry_id(trade_num)`
- `strategy.opentrades.entry_price(trade_num)`
- `strategy.opentrades.entry_time(trade_num)`
- `strategy.opentrades.entry_comment(trade_num)`
- `strategy.opentrades.profit(trade_num)`
- `strategy.opentrades.profit_percent(trade_num)`
- `strategy.opentrades.size(trade_num)`
- `strategy.opentrades.commission(trade_num)`
- `strategy.opentrades.max_runup(trade_num)`
- `strategy.opentrades.max_drawdown(trade_num)`
- `strategy.opentrades.max_runup_percent(trade_num)`
- `strategy.opentrades.max_drawdown_percent(trade_num)`
- `strategy.closedtrades.entry_bar_index(trade_num)`
- `strategy.closedtrades.entry_id(trade_num)`
- `strategy.closedtrades.entry_price(trade_num)`
- `strategy.closedtrades.entry_time(trade_num)`
- `strategy.closedtrades.entry_comment(trade_num)`
- `strategy.closedtrades.exit_bar_index(trade_num)`
- `strategy.closedtrades.exit_id(trade_num)`
- `strategy.closedtrades.exit_price(trade_num)`
- `strategy.closedtrades.exit_time(trade_num)`
- `strategy.closedtrades.exit_comment(trade_num)`
- `strategy.closedtrades.profit(trade_num)`
- `strategy.closedtrades.profit_percent(trade_num)`
- `strategy.closedtrades.size(trade_num)`
- `strategy.closedtrades.commission(trade_num)`
- `strategy.closedtrades.max_runup(trade_num)`
- `strategy.closedtrades.max_drawdown(trade_num)`
- `strategy.closedtrades.max_runup_percent(trade_num)`
- `strategy.closedtrades.max_drawdown_percent(trade_num)`

## syminfo.*

Variables: `syminfo.ticker`, `syminfo.tickerid`, `syminfo.main_tickerid`, `syminfo.prefix`, `syminfo.root`, `syminfo.description`, `syminfo.basecurrency`, `syminfo.currency`, `syminfo.type`, `syminfo.timezone`, `syminfo.session`, `syminfo.mintick`, `syminfo.pointvalue`, `syminfo.unit`, `syminfo.minmove`, `syminfo.pricescale`, `syminfo.mincontract`, `syminfo.volumetype`, `syminfo.country`, `syminfo.sector`, `syminfo.industry`

## ta.*

Variables: `ta.accdist`, `ta.tr`, `ta.obv`, `ta.iii`, `ta.nvi`, `ta.pvi`, `ta.pvt`, `ta.wad`, `ta.wvad`, `ta.vwap`

- `ta.accdist(length)`
- `ta.alma(series, length, offset, sigma, floor)`
- `ta.atr(length)`
- `ta.barssince(condition)`
- `ta.bb(series, length, mult)`
- `ta.bbw(series, length, mult)`
- `ta.cci(source, length)`
- `ta.change(source, length)`
- `ta.cmo(series, length)`
- `ta.cog(source, length)`
- `ta.correlation(source1, source2, length)`
- `ta.cross(source1, source2)`
- `ta.crossover(source1, source2)`
- `ta.crossunder(source1, source2)`
- `ta.cum(source)`
- `ta.dev(source, length)`
- `ta.dmi(diLength, adxSmoothing)`
- `ta.adx(diLength, adxSmoothing)`
- `ta.ema(source, length)`
- `ta.falling(source, length)`
- `ta.highest(source=high, length)`
- `ta.highestbars(source=high, length)`
- `ta.hma(source, length)`
- `ta.kc(series, length, mult, useTrueRange)`
- `ta.kcw(series, length, mult, useTrueRange)`
- `ta.linreg(source, length, offset)`
- `ta.lowest(source=low, length)`
- `ta.lowestbars(source=low, length)`
- `ta.macd(source, fastlen, slowlen, siglen)`
- `ta.max(source)`
- `ta.median(source, length)`
- `ta.mfi(series, length)`
- `ta.min(source)`
- `ta.mode(source, length)`
- `ta.mom(source, length)`
- `ta.percentile_linear_interpolation(source, length, percentage)`
- `ta.percentile_nearest_rank(source, length, percentage)`
- `ta.percentrank(source, length)`
- `ta.pivothigh(source=high, leftbars, rightbars)`
- `ta.pivotlow(source=low, leftbars, rightbars)`
- `ta.pivot_point_levels(type, anchor, developing)`
- `ta.range(source, length)`
- `ta.rci(source, length)`
- `ta.rising(source, length)`
- `ta.rma(source, length)`
- `ta.roc(source, length)`
- `ta.rsi(source, length)`
- `ta.sar(start, inc, max)`
- `ta.sma(source, length)`
- `ta.stdev(source, length, biased)`
- `ta.stoch(source, high, low, length)`
- `ta.sum(source, length)`
- `ta.supertrend(factor, atrPeriod)`
- `ta.swma(source)`
- `ta.tr(handle_na)`
- `ta.tsi(source, short_length, long_length)`
- `ta.valuewhen(condition, source, occurrence)`
- `ta.variance(source, length, biased)`
- `ta.vwap(source, anchor, stdev_mult)`
- `ta.vwma(source, length)`
- `ta.wma(source, length)`
- `ta.wpr(length)`

## table.*

Variables: `table.all`

- `table.new(position, columns, rows, bgcolor, frame_color, frame_width, border_color, border_width, force_overlay)`
- `table.cell(table_id, column, row, text, width, height, text_color, text_halign, text_valign, text_size, bgcolor, tooltip, text_font_family, text_formatting)`
- `table.cell_set_bgcolor(table_id, column, row, bgcolor)`
- `table.cell_set_height(table_id, column, row, height)`
- `table.cell_set_text(table_id, column, row, text)`
- `table.cell_set_text_color(table_id, column, row, text_color)`
- `table.cell_set_text_font_family(table_id, column, row, text_font_family)`
- `table.cell_set_text_formatting(table_id, column, row, text_formatting)`
- `table.cell_set_text_halign(table_id, column, row, text_halign)`
- `table.cell_set_text_size(table_id, column, row, text_size)`
- `table.cell_set_text_valign(table_id, column, row, text_valign)`
- `table.cell_set_tooltip(table_id, column, row, tooltip)`
- `table.cell_set_width(table_id, column, row, width)`
- `table.clear(table_id, start_column, start_row, end_column, end_row)`
- `table.delete(table_id)`
- `table.merge_cells(table_id, start_column, start_row, end_column, end_row)`
- `table.set_bgcolor(table_id, bgcolor)`
- `table.set_border_color(table_id, border_color)`
- `table.set_border_width(table_id, border_width)`
- `table.set_frame_color(table_id, frame_color)`
- `table.set_frame_width(table_id, frame_width)`
- `table.set_position(table_id, position)`

## ticker.*

- `ticker.new(prefix, ticker, session, adjustment)`
- `ticker.modify(tickerid, session, adjustment)`
- `ticker.standard(symbol)`
- `ticker.inherit(from_tickerid, symbol)`
- `ticker.heikinashi(symbol)`

## timeframe.*

Variables: `timeframe.period`, `timeframe.main_period`, `timeframe.multiplier`, `timeframe.isdaily`, `timeframe.isweekly`, `timeframe.ismonthly`, `timeframe.isdwm`, `timeframe.isintraday`, `timeframe.isminutes`, `timeframe.isseconds`, `timeframe.isticks`

- `timeframe.in_seconds(timeframe)`
- `timeframe.from_seconds(seconds)`
- `timeframe.change(timeframe)`

## Constants

- `color.*`: aqua, black, blue, fuchsia, gray, green, lime, maroon, navy, olive, orange, purple, red, silver, teal, white, yellow
- `format.*`: inherit, price, volume, percent, mintick, minitick
- `dayofweek.*`: sunday, monday, tuesday, wednesday, thursday, friday, saturday
- `hline.*`: style_dashed, style_dotted, style_solid
- `barmerge.*`: gaps_on, gaps_off, lookahead_on, lookahead_off
- `scale.*`: right, left, none
- `order.*`: ascending, descending
- `alert.*`: freq_once_per_bar, freq_all, freq_once_per_bar_close
- `size.*`: auto, tiny, small, normal, large, huge
- `input.*`: bool, integer, float, string, symbol, resolution, session, source, color, time, price
- `location.*`: abovebar, belowbar, top, bottom, absolute
- `label.*`: style_none, style_xcross, style_cross, style_triangleup, style_triangledown, style_flag, style_circle, style_arrowup, style_arrowdown, style_label_up, style_labelup, style_label_down, style_labeldown, style_label_left, style_label_right, style_label_lower_left, style_label_lower_right, style_label_upper_left, style_label_upper_right, style_label_center, style_square, style_diamond, style_text_outline
- `line.*`: style_solid, style_dashed, style_dotted, style_arrow_left, style_arrow_right, style_arrow_both
- `position.*`: bottom_center, bottom_left, bottom_right, middle_center, middle_left, middle_right, top_center, top_left, top_right
- `xloc.*`: bar_index, bar_time
- `yloc.*`: abovebar, belowbar, price
- `extend.*`: none, left, right, both
- `text.*`: align_left, align_center, align_right, align_top, align_bottom, wrap_none, wrap_auto, format_none, format_bold, format_italic
- `font.*`: family_default, family_monospace
- `plot.*`: style_line, style_linebr, style_histogram, style_columns, style_circles, style_area, style_areabr, style_cross, style_stepline, style_stepline_diamond, style_steplinebr, linestyle_solid, linestyle_dashed, linestyle_dotted
- `shape.*`: xcross, cross, triangleup, triangledown, flag, circle, arrowup, arrowdown, labelup, labeldown, square, diamond
- `display.*`: none, all, pane, price_pane, data_window, status_line, price_scale
- `strategy.*`: long, short, fixed, cash, percent_of_equity
- `strategy.direction.*`: long, short, all
- `strategy.commission.*`: percent, cash_per_contract, cash_per_order
- `strategy.oca.*`: none, cancel, reduce
- `session.*`: regular, extended
- `adjustment.*`: none, splits, dividends
- `backadjustment.*`: inherit, on, off
- `settlement_as_close.*`: inherit, on, off
- `currency.*`: NONE, USD, USDT, EUR, AUD, GBP, NZD, CAD, CHF, HKD, JPY, NOK, SEK, SGD, TRY, ZAR, BTC, ETH, MYR, KRW, CNY, INR, RUB, TWD, PLN, CZK, MXN, BRL
- `math.*`: pi, e, phi, rphi
- `dividends.*`: gross, net
- `earnings.*`: actual, estimate, standardized
- `splits.*`: numerator, denominator

## Old names

Names of earlier Pine versions that still work: `security` (`request.security`), `heikinashi` (`ticker.heikinashi`), `heikenashi` (`ticker.heikinashi`), `tickerid` (`syminfo.tickerid`), `ticker` (`syminfo.ticker`), `period` (`timeframe.period`), `interval` (`timeframe.multiplier`), `isintraday` (`timeframe.isintraday`), `isdaily` (`timeframe.isdaily`), `isweekly` (`timeframe.isweekly`), `ismonthly` (`timeframe.ismonthly`), `isdwm` (`timeframe.isdwm`), `n` (`bar_index`), `error` (`runtime.error`), `Log` (`runtime.log`), `integer` (`input.integer`), `resolution` (`input.resolution`), `session` (`input.session`), `symbol` (`input.symbol`), `source` (`input.source`), `dashed` (`line.style_dashed`), `dotted` (`line.style_dotted`), `solid` (`line.style_solid`).
