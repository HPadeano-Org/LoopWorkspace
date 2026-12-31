# Experimental bolus breakdown display — Loop 3.14.17

Port of the November 2026 experimental display-only change to the stable LoopWorkspace 3.14.17 commit `8ab14b84b9c04e944cbf1d6a5fcfdce30255e7bb` (Loop submodule `5cab50b90833a09dfa370ff0d69a56b2d19b4200`).

## Scope

- Meal bolus screen: carbohydrate-only estimate, overall difference from the existing Loop recommendation, and simplified signed glucose correction estimate (explicitly no active insulin/IOB).
- These are informational estimates, not actual components of Loop's predictive dosing algorithm; never add them together or use them as a dose.
- No changes to the existing recommendation, entered dose, delivery, pump communications, sensor integration, existing production build workflows, or release configuration.
- The patch is deliberately stored under `experimental/`, not `patches/`, so the normal signed build does not automatically apply it. The isolated checks apply it only to their temporary checkout.

## Verification

The exact patch context was checked on both Swift files from the pinned 3.14.17 Loop source. Local git apply and whitespace checks passed, and the five existing nonclinical source/arithmetic tests passed. This is not a Swift type check, runtime test, or validation of insulin delivery.

The separate CI jobs check the patch and build only for the iOS Simulator without signing, secrets or distribution. Review the CI results for this exact commit. Before any real-world deployment, the display must be independently reviewed for clinical safety (including override/time-dependent settings, stale data and misleading interpretation of simplified correction), and tested offline with synthetic data without a connected pump.

Do not merge or deploy this experimental change on the basis of compilation alone. The stable main and existing TestFlight build remain unchanged.
