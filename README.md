# Relay
Built by [@onlynaren](https://github.com/onlynaren) with AI assistance.

Relay is a browser-based sales planning tool. Generate possible work email formats from a name and a domain, then model how delivery, replies, customer conversions and costs affect campaign profitability. The two tools work independently. No mailbox lookup or message delivery takes place.

Open index.html in a modern browser. No installation, API key, tracking, or server is required. To deploy, put index.html at the repository root and use a static host with no build command. Run node test.cjs for the calculation and address checks.

## Demo
1. Show the 10 possible formats for Maya Patel at example.com. Only use addresses you have independently verified and have permission to contact. The tool sends nothing.
2. Show how 1,000 contacts become 950 deliveries, 38 replies and 3.8 expected wins. At ₹5,000 contribution per win and ₹10,000 cost, estimated net gain is ₹9,000 and ROI is 90%.
3. Reduce the reply rate to 2%. Expected wins fall to 1.9 and ROI drops to −5%. Explain why two whole wins are required to cover costs.
4. Reset the example. Show the invalid-domain and zero-cost cases.

## Proposed growth experiment
Compare a calculator-first landing page with an email-format-first page. Randomly split visitors and compare completed calculations per unique visitor. With approval, use a tagged signup link to compare resulting registrations. Keep names and addresses out of analytics. No traffic or conversion results are claimed.

## Scope
Uses deterministic JavaScript. AI assisted development. There is no runtime AI agent, mailbox verification, campaign sending or currency conversion. Latin names only. Use realistic inputs and treat fractional results as estimates.
