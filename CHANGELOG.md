# Osysharp.ProblemReports — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ReceiveProblemReport(…)` → `ProblemReport.Receive(…)`
  - `ReceivesProblemReports()` → `ProblemReport.TakenHere()`
- The REST route keeps its operation's name when the app says it: `new Endpoint(ProblemReport.Receive) { Name = "ReceiveProblemReport", Method = HttpMethod.Put, Path = "/{key}" }`.
  `ProblemReport`, `ProblemReportStep`, `ProblemReportReceipt`, `ProblemReportBody`, `ProblemReportsSetup`, `IProblemReceiver` and `policy ReportsProblems` keep their names; the wire is unchanged.
- A project moves when it bumps the kit: `use Osysharp.ProblemReports@1;`, then the calls above.
