# Day 11: Project: the UART peripheral

What I built: ...

What it printed: ...

What I learned: ...

![output](output_day11.png)

> How: open Day 11 in your ByteClass classroom and do its 5 steps, all in the browser. Fill the 3 lines above. Upload your screenshot as output_day11.png (that exact name) so the picture line shows it.

---
<details><summary>Only if you use a laptop with Git (not needed in the browser)</summary>

## Learn
- 4 registers: TXDATA, RXDATA, STATUS, CTRL
- TX and RX FIFOs, 8 deep each
- Loopback for self-test

## Steps
1. Open your repo folder. Laptop: open Git Bash (Windows) or Terminal (Mac / Linux) and run `cd cbc-internship-vlsi-design-l2` then `git pull`. Colab: in a cell run `!git clone https://github.com/<your-username>/cbc-internship-vlsi-design-l2.git` (first time only), then `%cd cbc-internship-vlsi-design-l2` and `!git pull`; in Colab put `!` before every command below.
2. Make the folder: `mkdir -p project/rtl day-11` (it is fine if it is already there).
3. Make the file `project/rtl/uart_periph.v`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== project/rtl/uart_periph.v =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `project/rtl/uart_periph.v`. Colab: start a new cell with the line `%%writefile project/rtl/uart_periph.v`, paste the script under it and run the cell.
4. Make the file `day-11/tb_smoke.v`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-11/tb_smoke.v =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-11/tb_smoke.v`. Colab: start a new cell with the line `%%writefile day-11/tb_smoke.v`, paste the script under it and run the cell.
5. Make the file `day-11/run.py`: in VS Code press File > New File, paste the part of the Script above from the line `# ===== day-11/run.py =====` down to the next `# =====` line, press Ctrl + S (Mac: Cmd + S) and save it as `day-11/run.py`. Colab: start a new cell with the line `%%writefile day-11/run.py`, paste the script under it and run the cell.
6. Run it from the repo folder: `python day-11/run.py`. Colab: `!python day-11/run.py`.
7. Read what it prints. No red error? Good. Take a screenshot of the output (Windows: Win + Shift + S, Mac: Cmd + Shift + 4) and save it as `output_day11.png`.
8. Open your Level 2 repo in GitHub Codespaces or VS Code and pull the latest files (`git pull`).
9. Make project/rtl/uart_periph.v, day-11/tb_smoke.v and day-11/run.py, then run: `python day-11/run.py`
10. Open uart_periph.v and tb_smoke.v on https://www.edaplayground.com and look at the waveform.
11. Finish `day-11/README.md`: 3 short lines (what you built, what it printed, one thing you learned) plus your answers to the steps above. Save the screenshot in the same folder as `output_day11.png` and add the line `![output](output_day11.png)`.
12. Save it on GitHub: `git add .` then `git commit -m "Day 11: Project: the UART peripheral"` then `git push`. (No Git on this computer? On your repo page press Add file > Upload files, drop the files into the right folder and press Commit changes.)
13. Open https://github.com/<your-username>/cbc-internship-vlsi-design-l2/tree/main/day-11 and check your files are there. Copy that address, paste it in the Day 11 box below and press Send. Day 12 opens at once.
14. Stuck? `ModuleNotFoundError` = run `pip install -r requirements.txt`. `python: command not found` = use `python3`. `No such file or directory` / `FileNotFoundError` = you are not in the repo folder: run `cd cbc-internship-vlsi-design-l2` first. Still stuck: ask in the class Q&A with a screenshot.

## Task
Build your practice shop's UART peripheral chip.

## Run
```
python day-11/run.py
```

Put your work in this folder, push, and send the folder link in ByteClass.

</details>
