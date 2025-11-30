# Konduit – utviklingskontekst for AI-assistent (Copilot/Codex)

## Prosjektbeskrivelse (kort)

Konduit er en ny, lettvekts etterfølger til `akv2k8s`, men **ikke** en fork.  
Målet er å gjøre hemmeligheter lagret i **Azure Key Vault** tilgjengelig for applikasjoner i **Kubernetes** på en enkel, sikker og moderne måte.

Designmål:
- Løse **ett problem skikkelig** (Key Vault → K8s secrets).
- Unngå enterprise-kompleksitet og «bloat».
- Minimal konfigurasjon, enkel drift, fokusert scope.
- God støtte for kommersiell modell senere, men kjernen holdes enkel.

Prosjektet skal **ikke** videreføre legacy-løsninger fra akv2k8s, men bruke moderne patterns og API-er.

---

## Viktige tekniske beslutninger så langt

1. **Ikke fork akv2k8s**
   - Konduit er et nytt repo, ikke et GitHub-fork.
   - Vi kan kopiere ideer/mønstre, men skriver kode og arkitektur på nytt.
   - Historikk og teknisk gjeld fra akv2k8s skal ikke videreføres.
   - Vi kan nevne i README at prosjektet er «inspirert av akv2k8s».

2. **Minimum Kubernetes-versjon**
   - Minimum støttet versjon: **Kubernetes 1.28+**.
   - Vi ønsker også å teste mot 1.29 og 1.30, men kommunisere 1.28+ som baseline.

3. **Autentisering mot Azure**
   - Konduit skal bruke **Azure Workload Identity** / federated credentials.
   - Vi skal **ikke** bruke `aad-pod-identity`.
   - Modell:
     - Pod → ServiceAccount → OIDC token → Azure Entra ID → Key Vault.
   - Konduit-controlleren får minimal RBAC i Kubernetes, kun det den trenger.

4. **Arkitektur – CRD-drevet modell**
   - Vi bruker en egen CRD, foreløpig tenkt som f.eks. `KonduitSecret`.
   - Flyten:
     1. Bruker definerer et `KonduitSecret`-objekt som peker til en Key Vault-secret/cert/key og beskriver hvordan den skal eksponeres i K8s.
     2. Konduit-controlleren leser CRD-en, henter verdien fra Key Vault.
     3. Konduit materialiserer verdien som en Kubernetes `Secret` (som så brukes av pods via env / volume / CSI osv.).
   - Ingen sidecar-agent i applikasjonspods.

5. **Teknologivalg og kodebase**
   - Språk: Go.
   - Bruk `controller-runtime` / `client-go` i versjoner som matcher K8s 1.28.
   - Multi-arch Docker-images (`linux/amd64` og `linux/arm64`).
   - GitHub Actions (eller tilsvarende) for:
     - build + test
     - image build + push
     - Helm chart release.

6. **Kubernetes API-kompatibilitet**
   - Kun moderne API-er:
     - `apps/v1` for Deployments/StatefulSets/DaemonSets.
     - `networking.k8s.io/v1` for Ingress.
     - `policy/v1` for PodDisruptionBudget.
     - `rbac.authorization.k8s.io/v1` for RBAC.
     - `apiextensions.k8s.io/v1` for CRDs.
     - `admissionregistration.k8s.io/v1` for eventuelle webhooks.
   - CRDs bruker `openAPIV3Schema` og har tydelige `required`-felter, enums m.m.

7. **ServiceAccount-tokens**
   - Ikke baser funksjonalitet på gamle, long-lived auto-mountede SA-tokens.
   - Bruk **Projected Service Account Tokens** med audience og expiry der det er relevant.

8. **Sikkerhet i controller-poden**
   - Defaults for Konduit-controller:
     - `runAsNonRoot: true`
     - `readOnlyRootFilesystem: true`
     - Ingen unødvendige Linux capabilities.
   - Skal spille godt med vanlige security policies i moderne clusters.

9. **Distribusjon**
   - Leveres med Helm chart (`apiVersion: v2`).
   - Konfigurasjon for Azure Workload Identity (tenant, client-id, audience osv. – uten å lagre hemmeligheter direkte i chart).
   - Mulighet til å sette ressursgrenser, tolerations, nodeSelectors.

10. **Observability**
    - Strukturert logging (JSON).
    - Prometheus-vennlige metrics:
      - Antall synkroniserte secrets.
      - Feil mot Key Vault.
      - Reconcile-varighet.
    - `livenessProbe` og `readinessProbe` som reflekterer:
      - om controller kjører.
      - om den får kontakt med K8s API og Key Vault (i det minste en grunnsjekk).

11. **Teststrategi**
    - Kind-basert integrasjonstest for K8s 1.28:
      - Installer CRDs og Konduit.
      - Opprett flere `KonduitSecret`-objekter.
      - Verifiser at Secrets blir opprettet/oppdatert som forventet.
    - Egen jobb for å kjøre tester mot 1.29 og 1.30 for å fange opp kommende breaking changes.

---

## Hva AI-assistenten bør fokusere på

Når du foreslår kode eller struktur for dette prosjektet, prioriter:

- Enkelhet over fleksibilitet.
- Moderne Kubernetes patterns (controller-runtime, reconciler, CRD-first).
- Workload Identity mot Azure Key Vault.
- Ren, forståelig Go-kode, ikke «smart» men uleselig.
- God separasjon mellom:
  - CRD/ API-lag
  - Azure Key Vault-klient
  - Reconcile-logikk
  - Konfig/bootstrapping.

Unngå:
- Legacy patterns fra akv2k8s som ikke er nødvendig i dag.
- Avhengighet til deprecated Kubernetes-funksjonalitet.
- Overdreven konfigurasjonskompleksitet.