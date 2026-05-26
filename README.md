# AllSim — Trial Program Releases

AllSim is a vehicle dynamics simulation suite for Formula Student teams. This
repository hosts trial-program installer releases for authorized teams under
signed agreement.

The repository does **not** host AllSim source code — source lives in a
separate private repository.

## Contents

- **Installer downloads** for stable AllSim trial-program releases — see the
  [Releases page](../../releases) for the current installer.
- [`LICENSE.txt`](./LICENSE.txt) — End-User License Agreement covering use of
  the AllSim software during the trial program.
- This README — trial-program overview, installation, and activation.

## Trial program at a glance

- **Eligibility:** registered Formula Student teams at accredited universities,
  on a non-commercial basis. Other use cases are not currently in scope.
- **Annual term.** Each license is valid for approximately one year from
  issuance, with a 30-day post-expiry grace period during which writes still
  function, after which the application transitions to read-only.
- **Per-user named licenses.** Each authorized team member receives their own
  signed license file. Licenses are not transferable between users.
- **Signed bilateral agreement required** before a license is issued.

Full terms in [`LICENSE.txt`](./LICENSE.txt).

## How to obtain a license

1. **Contact the licensor** at `emildahlen.se@gmail.com` with a brief
   description of your team, university, and intended use.
2. **Eligibility review** against the criteria above.
3. **Sign the bilateral agreement** — a short bilateral agreement is exchanged
   in PDF; both parties sign.
4. **Receive your license file** — a signed `license.toml` is emailed back to
   each named authorized user.
5. **Install and activate** per the instructions below.

The intake-to-issuance flow typically takes a few business days.

## Installation

### Prerequisites

- Windows 10 or Windows 11 (64-bit). Other operating systems are not currently
  supported.
- Approximately 100 MB of disk space for the installer payload (excluding
  result outputs you produce while using the tool).
- An installed
  [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) —
  typically pre-installed on Windows 10 and Windows 11; if absent, the
  installer will surface a prompt to install it.

### Install steps

1. Download the latest `AllSim-Setup-vX.Y.Z.exe` from the
   [Releases page](../../releases).
2. Run the installer. Accept the EULA when prompted — this is the legally
   binding clickwrap acceptance.
3. Choose an install location. The default is `C:\Program Files\AllSim\`; you
   may pick a user-writable directory to skip the administrator prompt.
4. Click **Install** and wait for completion.

### Activate

On first launch, the application displays an activation modal that blocks
until a valid license is loaded. Two ways to provide the license:

- **Via the activation modal:** click **Browse...** and point at the
  `license.toml` file emailed to you.
- **Manual placement:** copy the `license.toml` file to
  `%APPDATA%\AllSim\license.toml` before launching. The application will
  detect it on startup and skip the modal.

Once activated, the application enters its main interface. A first-launch
acknowledgment splash summarizes scope and intended use; acknowledge it to
continue.

### Subsequent launches

The license remains in place across launches. The application will:

- Display a **renewal-countdown banner** when the license is within 60 days
  of its expiration date.
- Display a **grace-period banner** when the license is past expiration but
  within the 30-day grace window. Writes still function during the grace
  window.
- Transition to **read-only mode** once the grace period elapses. In this
  state, the application can browse prior results but cannot run new
  simulations or save changes. A new license is required to resume full use.

## Renewal

Contact the licensor at `emildahlen.se@gmail.com` **at least two weeks
before** your license expiration date. Renewals are reviewed individually and
are not automatic.

## Reporting issues

If you encounter a problem with the software:

- **Use the "Report a bug" button** in the application's title bar — this
  opens a pre-filled report addressed to the licensor.
- **Alternatively, email the licensor directly** at `emildahlen.se@gmail.com`
  with the same information.

A useful report includes: the AllSim version (visible in the About panel); a
description of what you were doing; what you expected; what happened instead;
and any output files from a failed simulation run.

## License

The AllSim software is licensed under the terms in
[`LICENSE.txt`](./LICENSE.txt). The repository contents (README and
accompanying documentation) are provided as supporting material for the trial
program.

## No warranty

AllSim is provided **as is**, without warranty of any kind. In particular,
the software does not replace race-engineering judgment, and outputs require
validation against the physical vehicle. The licensor assumes no
responsibility for engineering decisions made on the basis of AllSim outputs.
See [`LICENSE.txt`](./LICENSE.txt) for the full warranty disclaimer.
