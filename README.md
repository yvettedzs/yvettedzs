## Hi there, I'm Yvette 👋  
<br>
<br>
📊 I turn commercial and customer data into decisions using SQL, Python, Tableau and Power BI, with a focus on marketing measurement (Bayesian MMM, geo tests, attribution), A/B testing, regression, and cohort, funnel and RFM analysis. I built these skills through <a href="https://turingcollege.com">Turing College</a>'s Data Analytics programme (admitted in the top 10% with a scholarship). I also hold the Microsoft PL-300 certification.  

<br>
<br>
Before moving into data I spent over ten years in commercial roles across food, healthcare, and B2B markets in Europe. At Starkey Hearing I supported strategic efforts to increase the Hungarian market share from 2% to 10% over five years through insight-led marketing.  
At NeoNectar my forecasting and pricing models enabled the proprietary product's listing on kifli.hu, one of Central Europe's fastest-growing online grocery platforms.  
<br>
<br>
My view on AI: it can write the code and run the numbers, but the analyst still owns two critical phases: framing the problem well and checking the output against commercial reality.  
💡 AI is my co-pilot, and business instinct is the captain.  
<br>  
<br>

### Key Projects  

<br>

📈 **Bayesian Marketing Mix Model & Geo Tests for a Second-Hand Marketplace** [Repo](https://github.com/yvettedzs/reloom-marketing-decision-intelligence) · [Live demo](https://yvettedzs.github.io/reloom-marketing-decision-intelligence/)  
`Python · PyMC · pymc-marketing · dbt · DuckDB · MCP`  

<details>  
<summary>Geo-test-calibrated Bayesian MMM that cut German search ROAS from 1.98 to 0.73 (truth 0.67), with an MCP app for budget what-ifs. Click for more.</summary>  

Simulated three years of daily spend and revenue for Reloom, a fictional second-hand fashion marketplace in seven European markets, with known true channel effects so every estimate could be checked. Built the data pipeline in dbt on DuckDB (11 models, 31 data tests), measured two geo tests with difference-in-differences, and fitted a Bayesian marketing mix model in pymc-marketing, calibrated with the test results. Calibration cut German paid search ROAS from 1.98 to 0.73 (truth 0.67), because search budgets follow demand and the uncalibrated model credited ads with sales that would have happened anyway. The recommended shift from online video into TV and paid social was right in direction, but the model forecast +€173k over 12 weeks against a true +€55k, so the gain should be sized with a geo test. Finally, an MCP server lets Claude answer budget what-ifs from the model, with 9 tools scored against the planted truth (10 of 12 checks pass).  

</details>  

<br>  

📊 Marketing Measurement & Budget Allocation Case Study [Repo](https://github.com/yvettedzs/nordvik-marketing-measurement) · [Live demo](https://yvettedzs.github.io/nordvik-marketing-measurement/demo/)  
`Python · synthetic control · attribution models · MCP`  

<details>  
<summary>Geo holdout and 8 attribution models on simulated data showed Meta's reported ROAS was not profitable, ending in a budget memo and a role-based MCP app in Claude. Click for more.</summary>  
  
Built a simulated 2-year, 6-market dataset for a fictional premium D2C brand and ran a geo holdout (synthetic control) and a discount pre/post analysis in Python, with orders as the outcome. The work showed that Meta's reported ROAS could not be confirmed as profitable and that a spring promotion cost about €1.2M in margin, and it ended in a one-page budget memo with a metric dictionary. I then simulated 250,000 customer journeys and compared 8 attribution models against the simulation's true channel effects. The choice of model alone could flip the profit verdict: 5 of 8 models called Meta profitable when it was not, and all 8 called Affiliates unprofitable when it was. A 30-day window also saw only 26% of a year's orders. Finally, I brought the analysis into Claude. An MCP server answers questions using the agreed metric definitions. An MCP app opens a role-based dashboard inside Claude, with 5 views, 3 access levels and an audit log, so each role can click through the evidence behind the memo.  

</details>  

<br>  

🐝 **Bee Bank Loyalty Programme Analytics** [Repo](https://github.com/yvettedzs/bee-bank-loyalty-lab) · [Live demo](https://yvettedzs.github.io/bee-bank-loyalty-lab/story/)  
`Python · DuckDB SQL · uplift modelling · Power BI`

A randomised holdout showed a savings-account campaign lifted openings by 3.1 points but paid 57.5% of its rewards to customers who would have opened anyway, and targeting by predicted uplift raises the return to up to €1.22 per reward euro.  

<br>  

🏷️ **GTM + GA4 Tracking Implementation Demo**  [Repo](https://github.com/yvettedzs/nordvik-tracking-demo)  
`Google Tag Manager · GA4 · Tag Assistant`  
  
Built GTM and GA4 tracking for a demo shop with five e-commerce events, and found broken UTMs and test traffic contamination in the reports.  

<br>  

🎯 **Life Insurance Lead Scoring, End to End**  [Repo](https://github.com/yvettedzs/life-insurance-lead-scoring)   
`Python · DuckDB SQL · Power BI`  

Generated 8,000 synthetic life insurance leads in Python, scored and tiered them with DuckDB SQL, and built a 3-page Power BI dashboard that shows sales which leads to call first.  

<br>  

🧬 **Socio-Technical Typology Cluster Analysis (Turing Capstone)**    
`Python · K-Means · Eurostat data`  

Clustered 30 European countries on 13 Eurostat datasets with K-Means, mapping national profiles across AI, skills, healthcare and sustainability.  

<br>  

🤖 **LLM-Powered CLI Chatbot** [Repo](https://github.com/yvettedzs/european-nature-chatbot)   
`Python · Anthropic API · prompt engineering`  

Developed a Python travel chatbot on the Anthropic API that recommends hidden natural places across Europe in local languages.  

<br>  

I'm looking for data analyst and decision science roles where commercial judgement counts as much as technical skill.  
Curious by nature.  Sharpened by experience.  Always learning.  
Feel free to connect on [LinkedIn](https://www.linkedin.com/in/yvettedezso/). 🤝  




<!--
**yvettedzs/yvettedzs** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
