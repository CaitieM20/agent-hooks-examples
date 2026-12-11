# Agent Hooks examples

End-to-end examples for the [Agent Hooks](https://github.com/responsibleai/agent-hooks)
specification and SDKs. Each example builds against a **published** SDK package, not SDK
source, so you can copy one out and run it on its own.

- Specification: [Agent Hooks 0.8](https://github.com/responsibleai/agent-hooks/blob/f5b6f649b7bb8f09a1260185d00828a14ecc308c/spec/0.8/AGENT-HOOKS-0.8.md)
- SDKs and conformance kit: [responsibleai/agent-hooks](https://github.com/responsibleai/agent-hooks)
- Walkthrough deck ("One session, ten interceptions"): [CaitieM20/agent-hooks#17](https://github.com/CaitieM20/agent-hooks/pull/17)

## Examples

| Language | Example | SDK package | What it shows |
|---|---|---|---|
| C# | [`csharp/SupportAgent`](csharp/SupportAgent/README.md) | [`ResponsibleAI.AgentHooks` 0.8.0-beta.1](https://www.nuget.org/packages/ResponsibleAI.AgentHooks/0.8.0-beta.1) | The deck's support-agent session: a declaration file, PII redaction by transform, an email policy deny lifted by human approval, a fail-open secret scanner, and one interception record per hook. The model and tool are simulated. |

## Architecture

How the C# `SupportAgent` example is wired. Everything outside the SDK box is example code or
configuration in this repo; the SDK box is the published NuGet package.

```mermaid
flowchart LR
    CLI["Program.cs<br/>CLI options"] --> RT["SupportAgentRuntime<br/>CreateEmitter"]
    DECL[("support-agent.hooks.json<br/>bindings, composition, on_error")] --> SDK
    RT -- "HostRegistry: hook kinds,<br/>approver, OnControlFailure" --> SDK

    subgraph NUGET["ResponsibleAI.AgentHooks 0.8.0-beta.1"]
        SDK["HookEmitter<br/>dispatch, compose, approve, record"]
    end

    CLI --> HOST["SupportAgentHost<br/>agent loop, 8 points"]
    HOST -- "EmitAsync(request)" --> SDK
    SDK -- "verdict + InterceptionRecord" --> HOST
    SDK --> HOOKS["Interceptors<br/>budget, pii, email-policy, secret-scan"]
    SDK -- "liftable deny" --> APP["Approver<br/>Console or Scripted"]
    SDK -. "control failure" .-> PRIN["Principal.Notify"]

    HOST -- "redacted messages" --> MODEL["SimulatedModel"]
    HOST -- "only if allowed" --> TOOL["SendEmailTool<br/>in-memory outbox"]
    HOST --> AUDIT[("AuditEntry JSONL<br/>host_envelope + record")]
```

Each audit line pairs a host-side `host_envelope` (`session_id`, `sequence`), which is host
bookkeeping and not part of Agent Hooks 0.8, with the SDK's payload-free `InterceptionRecord`
(verdicts, identities, `timestamp`, `trace`).

## Layout

Each language has its own top-level directory with its own build files, so languages build
independently:

```text
csharp/
  SupportAgent.sln            # all C# examples and their tests
  Directory.Build.props       # shared settings (net8.0, nullable, warnings as errors)
  Directory.Packages.props    # central package versions, including the SDK pin
  SupportAgent/               # the example
  SupportAgent.Tests/         # xUnit tests for the example
```

To add an example, put it under its language directory, add it to that language's solution (or
equivalent) and to the table above, and make sure CI builds, tests and runs it.

## Build and test (C#)

Requires the [.NET 8 SDK](https://dotnet.microsoft.com/download) or later.

```sh
cd csharp
dotnet build -warnaserror
dotnet test
dotnet run --project SupportAgent -- --approver approve
```

## License

[MIT](LICENSE), the same license as [responsibleai/agent-hooks](https://github.com/responsibleai/agent-hooks).
