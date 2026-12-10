# AI cost calculator

An indicator, not a quote: it shows roughly where the monthly price lands for each provider and option. The final price is set by the contract and the number of GPUs deployed.

- **Sliders:** people asking at the same time, questions a minute at the busiest moment, questions a month, text sent and answer length per question, and a minimum of 2 servers for dedicated.
- **Pay-per-use:** monthly cost per provider, with each provider's published rate limits (questions, tokens and answers at once a minute) and a warning when activity goes over them.
- **Dedicated managed and unmanaged:** monthly cost, the GPUs and servers needed, and how many questions a minute they can answer.
- **Models:** Qwen3.8-27B, gpt-oss-120b, DeepSeek V4.1 Flash, GLM-5.3, MiniMax-M2.5 and GLM-5.3-Flash.

Prices and limits were read from the providers' own price lists on 10 December 2026 and from the DAI pricing workbooks. Capacity per server is estimated from GPU memory and computing power; a load test should confirm it.

Open `index.html` in a browser. It needs an internet connection only for the fonts.
