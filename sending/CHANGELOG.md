# Osysharp.ProblemReports.Sending — changes

## 1.3.0
- `ProblemReportDelivery.TakeReceiverKey(url, body, headers?)`: POST to a receiver's enrolment address and keep the
  answer's `key` field as the secret `ProblemReceiverKey`, with `Http.PostToSecrets`. The key never becomes a value the
  app holds; the call answers a `ProblemReceiverKeyTaken` (`Taken`, `Status`, `Message`), never the key. Gated by
  `SendsProblemReports`.
- Additive: the secret's name and shape are unchanged, and a key set by hand keeps working. Nothing migrates.

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ProblemReceiverAddress()` → `ProblemReportDelivery.ReceiverAddress()`
  - `ProblemReceiverConfigured()` → `ProblemReportDelivery.ReceiverConfigured()`
  - `ProblemReportLine(…)` → `ProblemReportDelivery.Line(…)`
  - `ProblemReportOwed(…)` → `ProblemReportDelivery.MarkOwed(…)`
  - `SendOwedProblemReports()` → `ProblemReportDelivery.SendOwed()`
- `AttemptProblemReport`, `ClipReport` and `ProblemReportWait` are private members of `ProblemReportDelivery` (`Attempt`,
  `Clip`, `Wait`): only the delivery uses them.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.ProblemReports.Sending@1;`, then the calls above.
