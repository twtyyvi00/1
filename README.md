# deal-patrol

Free-tier deal patrol: collect free offers from public sources, verify each claim at the official source, dedupe, and label requirements (card / real-name / trial-to-paid). No auto-claiming.

福利巡检：从公开来源收集免费福利，逐条去官网核实、去重，并标注免绑卡/需绑卡/需实名。不自动领取。

## Usage
```bash
python3 patrol.py --ledger ledger.md --query "free API credits"
```
Uses only public search APIs you configure via environment variables. No credentials are stored in this repo.

## License
MIT
