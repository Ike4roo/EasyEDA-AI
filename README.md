# EasyEDA-AI

GUI utility for integrating AI agents with [EasyEDA Pro](https://pro.easyeda.com) on Windows 8 and later.

Helps install agent skills and start, stop and monitor the bridge between EasyEDA Pro and Codex, Claude, OpenClaw or other compatible agents.

This utility is used to simplify and organize the [original vendor instructions](https://github.com/easyeda/easyeda-api-skill).

## Version 1.2 and later

### First-time run

0. Make sure EasyEDA Pro 3.2.00 or later and an AI agent are installed.
1. Download the EasyEDA-AI archive from Releases and unpack it anywhere.
2. Check `Bridge.config.psd1`. Correct the paths if they differ on your machine.
3. Do not delete packages from `Template`. The GUI scans its subfolders automatically.
4. Start `EasyEDA-Bridge.vbs`.

<img width="710" height="591" alt="EasyEDA-AI V1.2 GUI" src="https://github.com/user-attachments/assets/017e2daf-f970-4912-8101-0a8a0d656be4" />

5. Select one backend:

   - `EasyEDA Agent (typed actions)` — select it in the GUI and press `Show connector`. Explorer will select the bundled `easyeda-agent-connector.eext`. The connector and CLI versions must match.
   - `Official EasyEDA API Skill` — install [Run API Gateway](https://github.com/easyeda/eext-run-api-gateway) or get it from the [EasyEDA extension marketplace](https://jlc-ext.com/item/oshwhub/run-api-gateway). This backend also requires [Node.js](https://nodejs.org).

6. Open EasyEDA and go to `Advanced → Extensions Manager`. Import the selected `.eext` file as a local extension.
7. Open `Installed`, enable the selected connector and allow external interactions. Then fully restart EasyEDA.

<img width="1142" height="780" alt="EasyEDA extension settings" src="https://github.com/user-attachments/assets/f44d0ff4-062b-40ca-946d-48906c64258a" />

8. In the GUI:

   - Select the backend.
   - Select the agent.
   - Select compatible add-ons if needed.
   - Press `Validate stack`.
   - Press `Apply stack to agent`.
   - Press `Start backend`.

9. Fully exit and reopen your AI agent to reload its skills and `PATH`. Opening only a new task is not enough.
10. Start EasyEDA manually or press `Start EasyEDA`.
11. Open your project in the AI agent and enjoy.

> Add-ons such as `Netlist verifier` do not provide an EasyEDA connector. They work through the selected backend.

### Next runs

1. Start `EasyEDA-Bridge.vbs`.
2. Make sure the runtime status is `running`. Press `Start backend` if necessary.
3. Press `Start EasyEDA`.
4. Enjoy.

---

## Versions below 1.2

### First-time run

0. Make sure EasyEDA Pro 3.2.00 or later and an AI agent are installed.
1. Install [Node.js](https://nodejs.org) using the system installer.
2. Download the EasyEDA-AI archive from Releases and unpack it anywhere.
3. Open the `Template` folder and leave exactly one required skill package. Delete the packages for agents you do not use, otherwise installation will fail.
4. Check `Bridge.config.psd1`. Correct the paths if they differ on your machine.
5. Install [Run API Gateway](https://github.com/easyeda/eext-run-api-gateway) or get it from the [EasyEDA extension marketplace](https://jlc-ext.com/item/oshwhub/run-api-gateway).
6. Open EasyEDA and go to `Advanced → Extensions Manager`. Import `run-api-gateway.eext` as a local extension.
7. Open `Installed → Run API Gateway → Config`. Enable `Allow interactive with external` and optionally `Show at header menu`. Then fully close EasyEDA.

<img width="1139" height="685" alt="EasyEDA extension settings" src="https://github.com/user-attachments/assets/59f0197f-1b09-4855-9acb-c5993b0acb1b" />

8. Start `EasyEDA-Bridge.vbs`.

<img width="516" height="310" alt="EasyEDA-AI legacy GUI" src="https://github.com/user-attachments/assets/82c7333f-50dc-4632-b56e-697ebd9df59d" />

9. Press `Install skill`, then `Start Bridge`.
10. Fully exit and reopen your AI agent.
11. Start EasyEDA manually or using the GUI button.
12. Open your project in the AI agent and enjoy.

### Next runs

1. Start `EasyEDA-Bridge.vbs`.
2. Press `Start Bridge`.
3. Press `Start EasyEDA`.
4. Enjoy.
