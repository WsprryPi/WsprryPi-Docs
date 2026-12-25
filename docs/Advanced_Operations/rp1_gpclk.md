# Raspberry Pi 5 RP1 GPCLK

On Raspberry Pi 5-family systems, the WsprryPi installer resolves, installs, and validates the RP1-GPCLK-DKMS provider and route administration. Fresh setup establishes neutral administration with no GPIO route and output disabled. After that step, an explicitly saved `rp1-gpclk` GPIO4/GPIO20 selection can be restored with transmission disabled. A retained pin for another backend is not route consent. The `/dev/rp1-gpclk` execution endpoint normally appears only when a route is selected. Si5351 remains a separate backend choice.

## Installation and ownership

RC.2.7 uses [station APT installation](../Install/index.md#before-conversion) to prepare the running kernel, install RP1 2.0.6, and coordinate runtime ownership. Older Pi models keep the dependency inactive. Finish recovery and remove any 1.x installation through its original owner before installing 2.x. Use [station removal](../Install/station_updates.md#removal-and-reset) to retire an owned runtime. Never delete ownership records to bypass a refusal.

After moving a card or cloning a station, review the board and transmitter in Setup. A changed board requires explicit confirmation before transmission can resume. A saved GPIO selection alone cannot authorize output.

Application startup recovery applies only when the saved transmit backend is `rp1-gpclk`. Other backends do not require RP1 restoration support in the application executable or depend on provider recovery records. RP1 recovery does not change their saved transmit or boot settings.

For RP1 operation, startup still requires an application executable with RP1 recovery support. If provider validation fails, an application with the required support can start idle for diagnostics. This does not authorize route restoration or output. An executable without the required recovery support is refused. See [interrupted updates](../Install/station_updates.md#interrupted-updates) for recovery steps.

RP1 plans use nominal **200 MHz pll_sys**, with intrinsic `-46.245 ppm` plus separately selected additional correction. That default is not a board-specific calibration or a new qualification result. See [calibration accounting](timing_calibration.md). Runtime readiness, exclusive ownership, and the application's bounded operation confirmation remain necessary. Saving a route or starting the application does not authorize transmission.

## Route identities

GPIO4 (header pin 7) and GPIO20 (header pin 38) are separate controller-managed routes. WsprryPi tracks five distinct facts:

- **Requested**: the operator's current draft or transaction request.
- **Persisted**: the route saved in WsprryPi configuration.
- **Configured**: the route reported by the managed route service.
- **Active**: the route reported by the loaded provider.
- **Eligible**: runtime protocol, capability, route, exclusive ownership, and cleanup checks permit the requested operation. Package versions and build labels are not an application provisioning whitelist.

Transmission is blocked unless all route identities match and eligibility is confirmed. There is no automatic route or backend fallback.

## Understand the status

Use the [band qualification table](output.md#band-qualification) and its numbered notes to check which modes qualify on each band. Keep these facts independent when reading API/diagnostic output:

- **Structural compatibility**: `Compatible-unqualified` means the provider's structural resource checks passed. It does not overwrite application qualification.
- **External scoped evidence**: The installed qualification bundle supplements the exact provider software and package identities recorded with the measurements. GPIO4 and GPIO20 have independent finite conducted TONE evidence at 14,097,100 Hz, 2 mA, and nominal 200 MHz pll_sys. Seven accepted lifecycle cases per route do not prove every band, mode, board, or kernel.
- **Application eligibility**: the requested band/mode/plan has its own policy. `not-evaluated` means no application plan was assessed. An observational route `eligible=false` is not a band-unavailability verdict.
- **Operational readiness, inhibition, ownership, and cleanup**: current state determines whether work can be admitted now. Unknown output is not off.

The original immutable provider compatibility manifest remains empty with `defaultState=Unavailable`. The separate supplement does not rewrite it, erase the accepted application band table, enroll a target, or grant transmission permission. Pi 5's accepted table retains 2200 m through 10 m, including 12 m; 6 m and 4 m remain unqualified, and 2 m/1.25 m/70 cm unavailable. Follow the full table's mode/scope notes rather than extending finite TONE evidence.

The normal Setup UI shows compact route actions and state. The detailed RP1 fact panel is intentionally hidden; use diagnostics/API or a support bundle for the additional evidence below.

## Change or remove a route

1. Stop transmission and wait for committed work, cancellation, cleanup, provider leases, and backend transactions to finish.
2. Open **Setup > Transmitter** and review Requested and Active.
3. Select GPIO4 or GPIO20 and choose **Switch route**, or select None and choose **Remove route**. Choose **Cancel** to discard the draft.
4. Keep the status dialog open while WsprryPi briefly disconnects. Confirm it reports the selected route as Active, or reports **Route removed**.

The application delegates route changes to the managed route service through its bounded interface. Route switching and removal happen in the current boot; they do not require a reboot. WsprryPi checks transaction generations and reconciles the reported route before it permits transmission.

**Remove route** returns the controller to a verified neutral state, removes the transmission consumer endpoint, keeps output disabled, and releases only the inhibitor owned by the route manager. If WsprryPi was running before the operation, the manager restarts it online and idle. If the service was already stopped or administrator-masked, it remains stopped or masked.

The separate recovery action is for an incomplete or inconsistent route transaction. Recovery is intentionally fail-closed: it stops WsprryPi and leaves the controller inhibited for operator investigation. It is not the normal way to remove a route.

If the route is removed but WsprryPi cannot be restored, transmission remains disabled, and the panel reports **Route removed; service unavailable**. Correct the reported service error, then retry the removal with the installed client, substituting the route that was removed:

```bash
sudo python3 /usr/lib/rp1-gpclk-dkms/runtime_route_client.py remove gpio4 --execute
```

If the manager is unavailable or reports an ownership conflict, leave transmission disabled and preserve the error details for troubleshooting.

## Diagnostic evidence

Runtime status reports the route facts known to the running application. Unknown active, eligibility, cleanup, or journal facts remain explicitly unknown rather than being inferred.

A support bundle adds independent read-only host evidence under `bundle/hardware/rp1-gpclk` and the corresponding command reports. It records scoped DKMS registration; the running kernel and header availability; kernel-specific filename, version, and `vermagic` for the consumer and route controller modules; loaded-module state; WsprryPi installation-record presence; endpoint and route-manager socket state; a route-journal inventory; the persisted route; and the runtime provider's read-only `inspect` result when available. Missing, inaccessible, unsafe, timed-out, or nonzero inspection results remain in the bundle as diagnostic evidence instead of stopping collection.

The collector also includes the maintained qualification consumer's verified local evidence status. Missing, invalid, inaccessible, or uninspected evidence remains explicit; collecting a bundle neither changes the evidence nor grants output authority. It does not copy the private installation record, change DKMS or routes, load modules, or establish new hardware/RF qualification.

<span id="qualification-cache-and-installed-commands"></span>
### Installed evidence and status

The core package supplies the qualification tool, pinned reference, and four evidence files under `/usr/lib/wsprrypi`. Complete any interrupted package operation before using the tool.

The bundle preserves evidence source `bb6815446beb9b96853ad5a353b0d355d4975710` and all four pinned SHA-256 identities. The bundle metadata identifies that evidence; no separate download is required. Installation and status need no evidence network refresh. The `refresh` command verifies local bundled bytes and optionally exports them; it does not fetch a release. A provider version alone is insufficient attribution.

For a local diagnostic on an installed host, the maintained consumer supports:

```bash
python3 /usr/lib/wsprrypi/rp1_qualification.py status --route gpio4
```

Use `gpio20` when inspecting that selected route. This performs bounded passive provider inspection and reads the verified installed bundle/ownership evidence; it never downloads or refreshes metadata. Read permissions must permit the installed provider and evidence inspection. Failure to inspect remains unknown; it is not permission to infer safe output. Route, exact source/package, both UAPIs, overlay/artifact inventory, and both loaded module build notes must agree before attribution. Wrong-route/build evidence is refused independently for each route.

- **Evidence missing**: the installed bundle is absent.
- **Evidence invalid**: corrupt or substituted bundle bytes cannot be verified.
- **Not inspected**: this response did not collect supplemental evidence.
- **Provider identity unverified** or unattributed evidence: available bytes cannot be bound to this installed runtime; retain the detailed reason.

These are evidence states, not substitutes for readiness or application policy. Use the installed application consumer above for supplemental evidence. See the [provider acceptance scope](https://github.com/WsprryPi/WsprryPi/blob/devel/docs/rp1-provider-acceptance.md) for retained installation/idle-runtime evidence, excluded rollback rehearsals, and exact source/build limitations.
