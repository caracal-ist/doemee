# AI-DLC State Tracking

## Project Information
- **Project Name**: Doemee
- **Tagline**: 達成しなくても良い、目標管理SNS
- **Project Type**: Greenfield
- **Start Date**: 2026-05-08T00:00:00Z
- **Current Stage**: INCEPTION - Workflow Planning
- **Primary Goal**: AWS Summit Japan 2026 AI-DLC Hackathon submission
- **Critical Deadlines**:
  - 2026-05-10 (Sun): Inception artifacts to public Git
  - 2026-05-12 (Tue) 12:00: Email repo URL to organizer
  - 2026-05-30 (Sat): Preliminary round (MVP demo + 1+ Construction completed)
  - 2026-06-26 (Fri): Final (AWS-deployed demo required)

## Workspace State
- **Existing Code**: No
- **Programming Languages**: N/A (no source code yet)
- **Build System**: N/A
- **Project Structure**: Empty
- **Reverse Engineering Needed**: No
- **Workspace Root**: /Users/user/priv-project/doemee

## Code Location Rules
- **Application Code**: Workspace root (NEVER in aidlc-docs/)
- **Documentation**: aidlc-docs/ only
- **Structure patterns**: See code-generation.md Critical Rules

## Stage Progress
### 🔵 INCEPTION PHASE
- [x] Workspace Detection
- [N/A] Reverse Engineering (Greenfield project)
- [x] Requirements Analysis (approved 2026-05-08)
- [x] User Stories (approved 2026-05-08)
- [x] Workflow Planning (plan generated, awaiting approval)
- [ ] Application Design (planned — EXECUTE per execution plan)
- [ ] Units Generation (planned — EXECUTE per execution plan)

### 🟢 CONSTRUCTION PHASE
- [ ] Functional Design (TBD, per-unit)
- [ ] NFR Requirements (TBD, per-unit)
- [ ] NFR Design (TBD, per-unit)
- [ ] Infrastructure Design (TBD, per-unit)
- [ ] Code Generation (per-unit)
- [ ] Build and Test

### 🟡 OPERATIONS PHASE
- [ ] Operations (PLACEHOLDER)

## Extension Configuration
| Extension | Enabled | Decided At |
|---|---|---|
| Security Baseline | Partial (hackathon-minimum: HTTPS, OAuth/JWT, Secrets management, no PII leak) | Requirements Analysis |
| Property-Based Testing | Partial — Option B (pure functions + serialization round-trips only, with test/shrink count caps) | Requirements Analysis |
