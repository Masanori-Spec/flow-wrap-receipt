# FlowWrapReceipt v1.0

[配布ZIPをダウンロード](./FlowWrapReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


An offline migration and regression receipt for Java AWT **FlowLayout**. Compare an original and proposed sequence of layout settings and permitted alternatives; preserve explicit observations of actual bounds, preferred/minimum sizes, baseline alignment, inferred row partition and boundary spill. Find the minimum permitted operation edit rather than guessing at a wrapping rule.

Practical example: with outer width 22, insets left/right 2/4 and hgap 3, available row width is 10. The pinned JVM can place widths 5+5 on the same row: its measured fitting test does not include the next hgap, while the actual row occupies 13. A width change from 25 to 21 can change the first partition; the first example finds a permitted width repair. With baseline alignment, the observed minimum size can also overstate the independent mathematical baseline requirement in an order-dependent way. This is a specific Java API comparison, not a generalized bin-packing tool. Existing WrapTrayBerth optimizes block order/spacing across widths for Godot HFlowContainer, not FlowLayout baseline/coordinate contracts; GridLayout, BoxLayout and GridBagLayout tools exercise different managers.

## Run offline

Requires Python 3.12, Linux OpenJDK 21.0.13.1 source-file launch (headless), standard library only. Other OS/Java versions return HOLD. No dependency install, network, real UI, document or arbitrary component is needed.

    python3 flow_wrap.py plan examples/01-wrap-threshold-gap-not-counted.json --out receipt.json --export replay
    python3 flow_wrap.py check examples/01-wrap-threshold-gap-not-counted.json receipt.json
    python3 replay/replay.py replay/recipe.json --out-dir reproduced

Use fresh output names. A match/repair export contains exact Python and Java replay sources, recipe, selected observations, full trace and fixture final bytes/evidence JSON. HOLD never creates a replay. check reruns and compares canonical receipts. Exit codes: 0 success/verified, 2 invalid input or receipt mismatch, 3 planning/replay HOLD.

## Contract and scope

Version 1, 1–8 steps, 1–4 fixtures, 1–60 observations. Each step has old and 1–5 distinct choices (first = proposed baseline). Operation example: {"op":"resize","args":[25,20]}. A fixture has align (0 LEFT, 1 CENTER, 2 RIGHT, 3 LEADING, 4 TRAILING), rtl and baseline Boolean flags, gaps [horizontal,vertical] each 0..8, size [width,height] each 0..128, insets [top,left,bottom,right] each 0..8, and four children. Each child spec is [preferredWidth,preferredHeight,minimumWidth,minimumHeight,baselineOffset,visible01], dimensions 0..32, minimum <= preferred, baselineOffset -1..31, visible 0/1. Baseline is synthetic: -1 absent, height zero absent, otherwise min(offset,height-1). IDs 0..3 in fixed order. Real setVisible is used. All children are custom lightweight components with fixed synthetic size getters; no fonts, real text or look-and-feel measurement.

- noop; reset (new fixture parent, cleared bounds, epoch increments; cumulative layout count retained).
- layout: explicit doLayout. Only this operation changes child geometry (reset creates new components).
- resize(width,height), gaps(h,v), align(code), rtl(0_or_1), baseline(0_or_1), insets(t,l,b,r).
- spec(id,pw,ph,mw,mh,baselineOffset,visible01), visible(id,0_or_1).

Setting changes update native size queries immediately but are not automatically laid out in this headless explicit-operation trace. Bounds before first layout are zero. Previously laid out hidden children retain bounds when excluded from subsequent layout. Even a container narrower than both horizontal insets plus gaps is supported as a bounded observed case with negative available row width; placement is not clipped or height constrained.

Observation: {"id":"keep","fixture":"Main","stage":2,"metric":"bounds","target":"old"}. Stage 0 initial; n after step n. target old preserves reference, candidate preserves proposed baseline, soft counts only toward the secondary objective. At least one hard view. Compare canonical JSON exactly. Minimize first the number of changed sites, second number of changed observations relative to the proposed baseline, third lexicographic choice vector. Evaluate the entire earliest feasible edit depth; cap (1–10000, default 10000) before completing that depth → hold_cap, even if a feasible vector was already found. Unknown model/native mismatch or unsupported runtime → hold_native, including later same-depth candidates. No infeasible or uncertain output.

## Observations

- Native: align/rtl/baseline/gaps/size/insets/children, bounds (x,y,w,h per fixed ID), sizes ([minimum,preferred]), epoch, layout_total, last_layout. flow_state groups config and bounds.
- minimum_visible_math/preferred_visible_math: mathematical single-row requirements respecting visible children and fixed baseline, with minimum_diff/preferred_diff. Actual minimum height may differ from mathematical baseline requirement.
- available_width, visible_ids, preferred_baselines, minimum_baselines.
- never_laid_out, configuration_matches_last_layout, predicted_current_rows (model prediction for current configuration).
- last_layout_rows and strict_gap_rows: independent algebraic grouping under measured fit vs conventional gap-inclusive rule. These are **model row attributions**, not native row IDs; resulting actual coordinates are checked against the JVM. row_partition_diff, row_used_widths (fit accumulator), row_gap_inclusive_widths, row_gap_accounting_delta, row_height_top ([y,height]), row_slack, row_oversized, row_width_overflow, gap_omission_accepts, zero_accumulator_accepts, zero_width_gap_delta_rows, row_baseline_positions, baseline_misalignment_rows. Last-layout metrics remain attributed to the last actual layout even after settings change.
- visible_bounds_span ([left,top,right,bottom], null without visible children), preferred_minus_visible_span, allocated_overflow_ids (outer rectangle), inner_width_overflow_ids (insets), horizontal_gap_overflow_ids / vertical_gap_overflow_ids (insets + intended gaps), last_layout_horizontal_overflow (last actual layout settings, not current settings), last_layout_visible_ids / last_layout_hidden_ids. These are explicit geometric comparisons, not actual clipping detection.
- state_changed, bounds_changed_ids, config_changed, visibility_changed_ids, new_epoch, layout_ran, hidden_bounds_retained, status/result/ready, state (full row), diagnostic, output_hex and size_bytes (canonical native observation excluding status/ready).

## Spec versus version-specific observations

Official FlowLayout documentation describes directional flow at preferred sizes, physical vs logical alignment, gaps, baseline alignment, and minimum/preferred size queries. The exact fit accumulator, integer rounding, baseline offset, and minimum-height formula below are **measured properties of the pinned implementation**, not unrestricted guarantees.

- The next child's width can pass the fit test before its gap is added; a row may exceed intended width. A zero accumulator can admit several zero-width children without accumulating their gaps, while actual positions still advance by each gap. An oversized first child is admitted regardless of row width.
- CENTER offset uses integer division toward zero, including negative slack. LEFT/RIGHT are physical (their shift changes with RTL); LEADING/TRAILING follow orientation. Asymmetric insets are measured in the native placement, not assumed to mirror identically.
- Mixed baseline rows align supported baseline positions; unsupported children are placed at vertical center. Available container height is not a wrapping limit. Preferred/minimum size are one-row requests, not actual wrapped footprint.
- For minimum size with baseline enabled, the pinned JVM's descent observation can use the running maximum minimum height rather than the current child's own height. With minimum heights/baselines 6/5 then 1/0, mathematical height is 6, observed 11 before vertical margins. Reverse order and/or alignOnBaseline false can change the difference. We preserve both and require exact native agreement with the version profile; never replace the measured value with the ideal secretly.

See VALIDATION.md for test counts and limits. Sources:
- [Java SE 21 FlowLayout](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/FlowLayout.html)
- [Java SE 21 Component](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/Component.html)
- [Java SE 21 Container](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/Container.html)

No arbitrary layout managers/children, live UI/input dispatch, real fonts, paint capture, platform screenshot, asynchronous invalidation, performance or universal novelty claim. MIT license (inherited notices retained).
