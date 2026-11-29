# AtlasLens

**Cross-Platform Relocation & Cost-of-Living Feasibility Engine**

[![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Expo Router](https://img.shields.io/badge/Expo_Router-57-000020?style=flat-square&logo=expo&logoColor=white)](https://docs.expo.dev/router/introduction/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?style=flat-square&logo=supabase&logoColor=black)](https://supabase.com/)
[![E2E Tests](https://img.shields.io/badge/E2E-Maestro_Suites-2563EB?style=flat-square)](./e2e)
[![CI](https://github.com/HaiderSalim/AtlasLens/actions/workflows/ci.yml/badge.svg)](https://github.com/HaiderSalim/AtlasLens/actions/workflows/ci.yml)

AtlasLens evaluates international relocation feasibility across global cities by modeling monthly housing, groceries, utilities, transit, neighborhood safety indices, and multi-currency budgets into structured feasibility dossiers (`Comfortable`, `Tight`, or `Unrealistic`).

---

## System Architecture

AtlasLens uses an **offline-first state hydration pattern** with optional **Supabase (PostgreSQL)** cloud synchronization so users can generate, bookmark, and compare city dossiers reliably even without network connectivity.

```mermaid
flowchart TD
    subgraph Presentation["Presentation & Routing (Expo Router + NativeWind)"]
        Explore["Explore & Presets (index.tsx)"]
        Wizard["4-Step Intake Wizard (wizard/[step].tsx)"]
        Dossier["Feasibility Dossier (report/[id].tsx)"]
        Compare["Side-by-Side Compare (compare.tsx)"]
        VaultUI["Saved Offline Vault (saved.tsx)"]
    end

    subgraph State["Typed Domain State (Zustand)"]
        WizardStore["useIntakeWizardStore"]
        VaultStore["useOfflineVaultStore"]
        ThemeStore["useThemeStore"]
    end

    subgraph Services["Domain Services & Persistence"]
        Generator["Feasibility & Currency Engine (reportGenerator.ts)"]
        LocalKV[("AsyncStorage Local Vault")]
        CloudDB[("Supabase PostgreSQL Sync")]
    end

    Wizard --> WizardStore
    WizardStore --> Generator
    Generator --> VaultStore
    Explore --> Dossier
    VaultStore --> Dossier
    VaultStore --> Compare
    VaultStore --> VaultUI
    VaultStore <-->|Hydrate & Persist| LocalKV
    VaultStore -.->|Optional Cloud Sync| CloudDB
```

---

## Key Engineering Highlights

- **Strict TypeScript Domain Modeling (`types/report.ts`):** Strongly typed intake parameters (`IntakeFormData`) and feasibility outputs (`RealityCheckReport`) covering currency normalization, cost breakdowns, neighborhood safety scores, and logistical warnings.
- **Offline-First Persistence (`store/useOfflineVaultStore.ts`):** Deterministic hydration on app boot via `AsyncStorage` with automatic pre-seeding and graceful fallback when `EXPO_PUBLIC_SUPABASE_URL` is unconfigured in local environments.
- **Multi-Currency Normalization (`constants/Currencies.ts`):** Real-time USD baseline conversion across user-selected currencies inside a 4-step stateful intake wizard.
- **Automated End-to-End Verification (`e2e/`):** Five Maestro YAML suites validating critical user journeys from initial explore state through wizard intake, dossier generation, multi-city comparison, and offline vault persistence.

---

## Repository Structure

```text
AtlasLens/
├── app/                  # File-based Expo Router screens (tabs, dynamic wizard & report routes)
├── components/           # Cross-platform UI primitives (.ts / .web.ts platform extensions)
├── constants/            # Theme tokens & currency exchange baselines
├── e2e/                  # Automated Maestro end-to-end test flows (01 through 05 + suite.yaml)
├── services/             # Feasibility scoring engine & Supabase client configuration
├── store/                # Typed Zustand stores (wizard state, offline vault, theme)
├── types/                # Core TypeScript interfaces
└── run-maestro.sh        # Linux E2E test runner script
```

---

## Local Development & Testing

### 1. Install Dependencies & Start Dev Server

```bash
npm install
npx expo start
```

Target a specific platform directly:

```bash
npm run web       # Web build
npm run android   # Android emulator / device
```

### 2. Typecheck & Run Automated E2E Suites

```bash
# Static TypeScript verification
npx tsc --noEmit

# Execute full Maestro E2E test suite on Linux
npm run test:e2e

# Or run individual flow suites
npm run test:e2e:explore
npm run test:e2e:wizard
npm run test:e2e:report
npm run test:e2e:compare
npm run test:e2e:saved
```

### 3. Optional Supabase Configuration

Create a `.env` file at the project root to enable cloud synchronization:

```env
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```
