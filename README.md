# EasyEDA-AI
Your own GUI control script/utility for integrate (create bridge) of AI-agent into EasyEDA Pro (https://pro.easyeda.com) on Windows 8 and later

Easily helps to integrate, start and stop the bridge between your AI-agent (Codex, Claude, openClaw between others that supports MCP)

### First-time run:

0. Make sure you have EasyEDA Pro >3.2.00 version installed and have any AI agent on your machine.
1. Install [node.js](https://nodejs.org) using system installer.
2. Download the EasyEDA-AI script archive from Releases, unpack anywhere you need. Go to '.\Template' folder and DELETE the skill you DO NOT need, otherwise will have error. E.g. "I have Codex aap, so I don't need Claude skill" or vice versa.
3. Find 'Bridge.config.psd1', check that paths of your machine are iqual to the file; fix instead.
4. Open EasyEDA Pro and install extension 'run-api-gateway <version>.eext' from [official 1 EasyEDA](https://github.com/easyeda/eext-run-api-gateway) or [official 2 EasyEDA](https://jlc-ext.com/item/oshwhub/run-api-gateway). in menu of EasyEDA go to 'Advanced -> Extensions Manager -> Installed' -> choose 'Run API Gateway' -> 'Config' -> mark checkboxes 'Allow interactive with external' and 'Show at header menu' (if you want). Close EasyEDA.
<img width="1139" height="685" alt="image" src="https://github.com/user-attachments/assets/59f0197f-1b09-4855-9acb-c5993b0acb1b" />

5. Find 'EasyEDA-Bridge.vbs' and run it. You'll see the GUI window
<img width="516" height="310" alt="image" src="https://github.com/user-attachments/assets/82c7333f-50dc-4632-b56e-697ebd9df59d" />

6. Leave in 'Template' folder the skill you need (see point 2 of this .md) of your agent and press 'Install skill', then 'Start Bridge'
7. Start EasyEDA manually or using button.
8. Create new agent and/or project, choose folder in your AI-agent menu and ...
9. Enjoy

### Next runs:
1. Double press 'EasyEDA-Bridge.vbs'
2. Press 'Start EasyEDA'
3. Enjoy
