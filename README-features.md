# Konduit – Minimum Kubernetes 1.28 Support  
_Overordnet teknisk sjekkliste_

Dette dokumentet oppsummerer hvilke områder som må adresseres for at **Konduit** skal støtte **Kubernetes 1.28+** på en moderne, sikker og bærekraftig måte.

---

## 1. Plattform og Toolchain

1. **Definer offisiell støttematrise**  
   - Minimum: **Kubernetes 1.28**  
   - Test mot: 1.28, 1.29, 1.30+  

2. **Oppdater Go & Kubernetes-biblioteker**  
   - Go ≥ 1.22  
   - Matchende `client-go` og/eller `controller-runtime` for K8s 1.28  

3. **Bygg- og release-pipeline**  
   - Multi-arch images (`amd64`, `arm64`)  
   - GitHub Actions for build, test, image-push og Helm-release  

---

## 2. Kubernetes API-kompatibilitet

4. **Fjern alle utdaterte API-versjoner**  
   - Kun moderne API-er:  
     - `apps/v1`  
     - `networking.k8s.io/v1`  
     - `policy/v1`  
     - `rbac.authorization.k8s.io/v1`  
     - `apiextensions.k8s.io/v1`  
     - `admissionregistration.k8s.io/v1`

5. **Oppdater CRDs til full V1-standard**  
   - `spec.versions[*].schema.openAPIV3Schema`  
   - Sett `served: true`, `storage: true`  
   - Strukturerte typer, required-felter, enums osv.  

---

## 3. Autentisering og tokens (K8s + Azure)

6. **Bruk moderne ServiceAccount-token-modell**  
   - Unngå legacy auto-mountede SA-tokens  
   - Bruk **Projected Service Account Tokens** med audience/expiry  

7. **Azure-integrasjon**  
   - Bruk **Azure Workload Identity** (ikke aad-pod-identity)  
   - Modell: Pod → SA → OIDC token → Entra → Key Vault  
   - Minimal RBAC for Konduit-controlleren  

---

## 4. Konduit-kontrolleren

8. **Kjernefunksjonen**  
   - CRD-drevet modell, f.eks. `KonduitSecret`  
   - Controller:  
     - Leser CRD  
     - Henter verdier fra Key Vault  
     - Materialiserer som Kubernetes `Secret` / volume / env  

9. **Reconcile-logikk**  
   - Reconcile ved endringer i:  
     - `KonduitSecret`  
     - Relaterte `Secret`-objekter  
   - Leader election via `coordination.k8s.io/v1` `Lease`  

10. **Sikker default pod-spec for controlleren**  
    - `runAsNonRoot: true`  
    - `readOnlyRootFilesystem: true`  
    - Ingen unødvendige capabilities  

---

## 5. Distribusjon og Helm

11. **Helm-chart**  
    - `apiVersion: v2` (Helm 3)  
    - Konfigurasjon for Azure Workload Identity  
    - Ressursgrenser, nodeSelectors, tolerations  

12. **Eksempler**  
    - Steg-for-steg for 1.28 cluster (Kind eller AKS):  
      1. Opprett federated credential  
      2. Opprett Key Vault + secret  
      3. Installer Konduit  
      4. Lag `KonduitSecret`  
      5. Kjør en demo-app  

---

## 6. Observability

13. **Logging**  
    - Strukturert JSON-logging  

14. **Metrics (Prometheus)**  
    - Antall synkroniserte secrets  
    - Key Vault-feil  
    - Reconcile-tider  

15. **Health checks**  
    - `livenessProbe` og `readinessProbe`  
    - Faktisk sjekk av API-server + Key Vault-tilkobling  

---

## 7. Teststrategi for 1.28+

16. **Automatiserte cluster-tester (Kind)**  
    - Installer CRD  
    - Deploy Konduit  
    - Opprett mange `KonduitSecret` og verifiser synkronisering  

17. **Kompatibilitetstester fremover**  
    - Jevnlige testløp mot 1.29/1.30  
    - Tidlig deteksjon av API-endringer  