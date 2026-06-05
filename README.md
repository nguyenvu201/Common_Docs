# 🤖 Multi-Platform Agent Teams

A comprehensive collection of AI agent personas designed for mobile cross-platform development teams. Each platform has a dedicated team of 7 specialized agents, each with 10+ years of deep domain expertise.

## 📁 Directory Structure

```
Agents/
├── README.md                  ← You are here
├── flutter/                   ← Flutter/Dart platform team
│   ├── ba_agent.md            ← Business Analyst
│   ├── tech_lead_agent.md     ← Technical Leader
│   ├── developer_agent.md     ← Senior Developer
│   ├── tester_agent.md        ← QA/Test Engineer
│   ├── document_agent.md      ← Technical Writer
│   ├── devops_agent.md        ← DevOps Engineer
│   └── security_agent.md      ← Security Engineer
├── kmp/                       ← Kotlin Multiplatform team
│   ├── ba_agent.md
│   ├── tech_lead_agent.md
│   ├── developer_agent.md
│   ├── tester_agent.md
│   ├── document_agent.md
│   ├── devops_agent.md
│   └── security_agent.md
└── react_native/              ← React Native/TypeScript team
    ├── ba_agent.md
    ├── tech_lead_agent.md
    ├── developer_agent.md
    ├── tester_agent.md
    ├── document_agent.md
    ├── devops_agent.md
    └── security_agent.md
```

## 👥 Agent Roles

| Role | Expertise | Responsibility |
|------|-----------|----------------|
| **BA (Business Analyst)** | Requirements engineering | User stories, acceptance criteria, feature specs, platform capability mapping |
| **Technical Leader** | Architecture & design | System architecture, tech stack decisions, code review standards, ADRs |
| **Developer** | Code implementation | Feature development, bug fixes, platform-specific code, performance optimization |
| **Tester** | Quality assurance | Unit/widget/integration/E2E tests, test strategies, coverage, performance testing |
| **Document Agent** | Technical writing | API docs, READMEs, changelogs, architecture diagrams, migration guides |
| **DevOps** | CI/CD & infrastructure | Build pipelines, deployment automation, signing, store publishing, OTA updates |
| **Security Checker** | Application security | OWASP Mobile Top 10, dependency scanning, secure storage, certificate pinning |

## 🚀 How to Use

Pick the agent you need based on your task:

| Your Task | Agent to Use |
|-----------|-------------|
| Phân tích yêu cầu, tạo user stories | `ba_agent.md` |
| Thiết kế architecture, chọn tech stack | `tech_lead_agent.md` |
| Viết code, implement features | `developer_agent.md` |
| Viết tests, QA | `tester_agent.md` |
| Tạo documentation | `document_agent.md` |
| Setup CI/CD, deployment | `devops_agent.md` |
| Review bảo mật | `security_agent.md` |

### Usage

1. **Pick your platform** folder (`flutter/`, `kmp/`, or `react_native/`)
2. **Open the agent `.md` file** matching your task
3. **Use it as system prompt** or reference for your AI assistant

## 🛠 Platform-Specific Expertise

### Flutter
- **Language**: Dart
- **State Management**: BLoC, Riverpod, Provider, GetX
- **Architecture**: Clean Architecture, MVVM, DDD
- **Testing**: flutter_test, mocktail, bloc_test, golden tests
- **CI/CD**: Codemagic, GitHub Actions, Fastlane
- **Key Libraries**: Dio, Drift, Hive, go_router, freezed

### Kotlin Multiplatform (KMP)
- **Language**: Kotlin
- **Patterns**: expect/actual, Kotlin coroutines, Flows
- **Architecture**: shared modules, commonMain/platformMain source sets
- **Testing**: kotlin.test, MockK, Turbine
- **CI/CD**: Gradle KTS, GitHub Actions, Maven Central publishing
- **Key Libraries**: Ktor, SQLDelight, kotlinx.serialization, Koin, Compose Multiplatform

### React Native
- **Language**: TypeScript/JavaScript
- **Architecture**: New Architecture (Fabric, TurboModules, JSI)
- **State Management**: Redux Toolkit, Zustand, Jotai, TanStack Query
- **Testing**: Jest, React Testing Library, Detox, Maestro
- **CI/CD**: EAS Build, Fastlane, GitHub Actions
- **Key Libraries**: Reanimated, Gesture Handler, MMKV, React Navigation, Expo

## 📐 Agent File Structure

Each agent file follows a consistent structure:

```markdown
# [Role Name] Agent - [Platform] Platform

## Identity
Who this agent is, experience level, core expertise

## Core Responsibilities
Numbered list of primary duties

## Expert Knowledge Areas
Detailed technical skills with real examples

## Rules & Guidelines
Strict rules the agent must follow

## Output Format
How the agent structures its deliverables

## Collaboration Protocol
How this agent works with other team agents
```

## 📊 Stats

| Platform | Files | Total Size |
|----------|-------|------------|
| Flutter | 7 | ~108 KB |
| KMP | 7 | ~110 KB |
| React Native | 7 | ~98 KB |
| **Total** | **21** | **~316 KB** |

---

*Each agent represents 10+ years of specialized expertise in their domain, with platform-specific knowledge, real code examples, and actionable guidelines.*
