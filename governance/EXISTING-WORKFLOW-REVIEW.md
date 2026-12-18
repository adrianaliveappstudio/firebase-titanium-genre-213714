# Existing workflow review

**Reviewed:** 2026-12-18  
**Default branch:** `main`

## Azure Web App workflow

The existing `.github/workflows/main_microsoft-adrianamedia.yml` is configured to run on pushes to `main` and manual dispatch. It:
- uses a Windows runner;
- sets up Microsoft JDK 11;
- runs `mvn clean install`;
- uploads `target/*.jar`;
- deploys the JAR to Azure Web App `Microsoft-adrianamedia`, Production slot;
- authenticates using the GitHub Actions secret `AZUREAPPSERVICE_PUBLISHPROFILE_E2578022EEE24E2C8D6620CE42022477`.

## Compatibility concern

The root `package.json` identifies this repository as `react-native-firebase` and defines Yarn/Lerna build, lint, TypeScript, Android, iOS, and Jest tasks. The Azure workflow's Maven/JAR build does not obviously match that project type.

This is a configuration concern, not proof that the workflow is broken or that the Azure Web App is incorrect. Preserve the workflow and its history; do not run it, edit it, or push to `main` until the intended application-to-Web-App mapping is confirmed.

## Release boundary

The governance branch and its pull-request checks do not target Azure. Do not merge this branch to `main` as a deployment action. Any future production deployment requires a separately reviewed, explicitly approved release plan.
