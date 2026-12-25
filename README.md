# Divine Nexus Mobile

Progetto Expo/React Native (TypeScript) con backend Express e tRPC. L'interfaccia comprende una chat con quattro identità AI, una schermata delle automazioni e una console. Il backend della chat attuale usa Groq; la lista delle automazioni contiene dati dimostrativi. Non è una distribuzione pronta per la produzione.

## Struttura

- [`app/`](app/) — schermate Expo Router.
- [`components/`](components/), [`hooks/`](hooks/), [`lib/`](lib/) — UI, stato, autenticazione e client.
- [`server/`](server/) — API, router, autenticazione e integrazioni.
- [`drizzle/`](drizzle/) — schema e migrazioni database.
- [`tests/`](tests/) — test Vitest (autenticazione e API Groq).
- [BUILD_GUIDE.md](BUILD_GUIDE.md), [design.md](design.md), [todo.md](todo.md) — guida di build, design e lavoro ancora previsto.

## Sviluppo locale

Requisiti dichiarati dalla guida: Node.js 22+ e pnpm 9+. Il progetto fissa pnpm 9.12.0 nel manifest.

```bash
pnpm install --frozen-lockfile
pnpm dev
```

`pnpm dev` avvia il server di sviluppo e Metro per il web. Usare soltanto in un ambiente locale fidato. Per i dispositivi mobili sono presenti anche gli script `pnpm android` e `pnpm ios`.

La chat richiede `GROQ_API_KEY`; la guida di build documenta la configurazione dell'autenticazione. Tenere le credenziali lato server, in un file locale ignorato da Git o nel gestore dei segreti del servizio. Non commettere valori reali.

## Verifiche previste

```bash
pnpm check
pnpm lint
pnpm test
pnpm build
```

Questi comandi sono definiti in [package.json](package.json). Non sono stati eseguiti durante la preparazione di questo documento; alcune prove possono richiedere configurazione locale. Il progetto non include attualmente un workflow GitHub Actions di build APK sul ramo principale: la relativa sezione di BUILD_GUIDE.md va verificata prima di usarla. La build e la distribuzione EAS sono descritte separatamente nella guida e non sono una conferma di un APK pubblicato.

Prima di esporre il backend a Internet occorre rivedere autenticazione, autorizzazioni e configurazione del traffico, e verificare la disponibilità effettiva dei provider.
