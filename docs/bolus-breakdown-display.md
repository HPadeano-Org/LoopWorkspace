# Experimental Loop bolus breakdown display — organization workspace

This branch copies the display-only experimental patch from `hugopadeano/LoopWorkspace`, developed on 2026-11-29. **Do not deploy it for controlling an insulin pump on the basis of compilation success.**

## Content
- `patches/bolus-breakdown-display.patch`: adds carbohydrate-only estimate, signed simplified glucose correction, and overall difference from Loop's existing bolus recommendation to the meal bolus screen. Informational only. The simplified correction ignores insulin on board and predictive safety logic and must not be added to the actual recommendation.
- `tests/test_bolus_breakdown_patch.py`: elementary nonclinical source-invariant checks and synthetic arithmetic fixtures.
- `.github/workflows/validate_bolus_ui_patch.yml`: patch/context and Swift syntax checks.
- `.github/workflows/compile_bolus_simulator.yml`: simulator compilation only, without signing, IPA generation or TestFlight distribution.
- `.github/workflows/build_loop.yml`: **on this branch only**, selects only `.patch` files and validates them before applying; otherwise retains the original signed-build / TestFlight release process.

## Compatibility
- Organization Loop submodule pinned at `813f07cb18bf0d31c2dbd720b68703e454d9691e`, matching the personal source workspace.
- Original organization `main` and its secrets are unchanged.

## Verification required
1. Check this organization's PR CI status on the exact head commit.
2. Independently review all Swift diffs, time-dependent target/sensitivity selection and glucose data freshness handling.
3. Verify the experimental UI offline with synthetic values and no connected pump.
4. Validate device safety separately; compilation and source checks are not medical validation.
5. Do not merge or use signed build / TestFlight release workflow without an appropriately reviewed device deployment plan.

No Apple keys, PAT values or Match passwords have been moved, read or copied.
