# Rightmove Plus API integration and MCP server: connect Rightmove Plus to ChatGPT, Claude and any AI agent

**Rightmove Plus API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Rightmove Plus account.** Rightmove has a ChatGPT app for home hunters, but no official MCP server or app for your Rightmove Plus account; its feeds are for certified software providers (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Rightmove Plus account to any AI agent, so you ask in plain words and the AI helps you answer enquiries and read branch reports.

## What you can ask

> Show today's Rightmove enquiries with the property and what each applicant asked, and draft a reply to each. Send nothing yet.

> How many email and phone leads did each branch get from Rightmove this week, and which listings got none?

> List my live listings with fewer than 10 photos, no floorplan or no views in 14 days.

> Pull my market share report for my default patch and compare this month with last month.

> Add up this quarter's Rightmove invoices and divide by the leads each branch got.

## What UK estate and letting agents ask their AI to do in Rightmove Plus

From UK estate and letting agents' posts on Reddit, forums, review sites and the Rightmove Plus help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Answer new enquiries first | "Show today's Rightmove enquiries with the property and what each applicant asked, and draft a reply to each. Send nothing yet." | Daily |
| Weekly lead report per branch | "How many email and phone leads did each branch get from Rightmove this week, and which listings got none?" | Weekly |
| Listings that need a refresh | "List my live listings with fewer than 10 photos, no floorplan or no views in 14 days." | Weekly |
| Market share in my patch | "Pull my market share report for my default patch and compare this month with last month." | Monthly |
| Rightmove spend against leads | "Add up this quarter's Rightmove invoices and divide by the leads each branch got." | Quarterly |
| Keep the branch profile current | "Update our Premium Agent Profile with the latest testimonials and about us text after my OK." | Monthly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Rightmove Plus API

Rightmove's Real Time Data Feed and Commercial Listings API go through software providers Rightmove certifies; there is no self-serve key in Rightmove Plus (checked 26 Nov 2026). With Cotlet.dev you build your own Rightmove Plus API: show your AI agent a job once in your signed-in Rightmove Plus account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/rightmove-plus

Endpoints you can build in a few minutes (none of them exists until you build it):

- `leads-by-branch`: Email and phone leads per branch and listing for the period you name
- `new-enquiries`: Applicant, property and message since a time
- `market-share`: Your share of new listings and sales agreed for a month
- `reply-enquiry`: A reply sent to the applicant you name

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/leads-by-branch`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Rightmove Plus tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"rightmove-plus":{"command":"uvx","args":["rightmove-plus-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t rightmove-plus-mcp .
docker run -i --rm -e COTLET_API_KEY rightmove-plus-mcp
```

Tools: `rightmove_plus_guide`, `rightmove_plus_status`, `rightmove_plus_open`, `rightmove_plus_read`, `rightmove_plus_click`, `rightmove_plus_type`, `rightmove_plus_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install rightmove-plus-mcp        # or run it once: uvx rightmove-plus-mcp connect
rightmove-plus-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 rightmove_plus_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 rightmove_plus_agent.py status    # is Rightmove Plus ready in your Cotlet.dev account
python3 rightmove_plus_agent.py guide     # Rightmove Plus screens and sign-in link
python3 rightmove_plus_agent.py read      # open Rightmove Plus, read the page, close the browser
python3 rightmove_plus_agent.py tools     # list Cotlet.dev tools
python3 rightmove_plus_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Rightmove Plus

These are real jobs Rightmove Plus users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Rightmove Plus account.

### Enquiries and replies

#### Can AI answer new Rightmove Plus enquiries for my agency and draft a reply to each applicant?

Yes. Rightmove Plus collects applicant enquiries in Enquiry Manager. With Cotlet, ChatGPT or Claude reads today's enquiries in your signed-in account, adds the property and what each applicant asked, and drafts a reply for each. Nothing is sent until you say yes.

Ask your agent: "Show today's Rightmove enquiries with the property and what each applicant asked, and draft a reply to each. Send nothing yet."

As an API endpoint: Yes. Save the enquiry read as an endpoint in Cotlet and call it every hour from n8n, Make, Zapier or a script to get new enquiries with a draft reply.

### Leads and reports

#### How many email and phone leads did each branch get from Rightmove Plus this week, and can I get that into a spreadsheet?

Yes. Rightmove Plus shows the lead report with emails and calls on screen, and its feeds are only for listing upload. With Cotlet, your agent reads the report in your signed-in account, gives you the leads per branch for the week, lists the listings with none and fills a Google Sheet or a CSV.

Ask your agent: "How many email and phone leads did each branch get from Rightmove this week, and which listings got none?"

As an API endpoint: Yes. Save the report read as an endpoint in Cotlet that takes a period, and call it every Monday from n8n, Make or Zapier to update a sheet.

#### How do I see my market share in Rightmove Plus and compare this month with last month?

Yes. Rightmove Plus has Market Share Reports, which open inside the account. With Cotlet, ChatGPT or Claude pulls the report for your default patch in your signed-in account, reads this month and last month and gives you the change in a short table.

Ask your agent: "Pull my market share report for my default patch and compare this month with last month."

As an API endpoint: Yes. Save the read as an endpoint in Cotlet and call it on the first of each month from n8n, Make or a script to log the figures in a sheet.

#### Is Rightmove Plus worth the fee? Can AI divide my Rightmove invoices by the leads each branch got?

Partly. Rightmove Plus shows invoices and the lead report separately. With Cotlet, your agent reads this quarter's invoices and the leads per branch in your signed-in account and works out the cost per lead for each branch. The answer to worth it stays your call.

Ask your agent: "Add up this quarter's Rightmove invoices and divide by the leads each branch got."

As an API endpoint: Yes. Save the calculation as an endpoint in Cotlet and call it every quarter from n8n, Make or a script to send the table to your directors.

### Listings and profile

#### Can AI list my live Rightmove Plus listings that need better photos, a floorplan or a refresh?

Yes. Rightmove Plus shows each listing with its photos, floorplan and performance. With Cotlet, ChatGPT or Claude goes through your live listings in your signed-in account and lists those with fewer than 10 photos, no floorplan or no views in 14 days. It only reads.

Ask your agent: "List my live listings with fewer than 10 photos, no floorplan or no views in 14 days."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to email each branch its list.

#### Can AI keep our Premium Agent Profile in Rightmove Plus current with the latest testimonials and about us text?

Yes. Rightmove Plus lets you update your Premium Agent Profile under Branch Marketing. With Cotlet, your agent fills in the new testimonials and about us text from your own source in your signed-in account and shows you the change. Nothing changes until you say yes.

Ask your agent: "Update our Premium Agent Profile with the latest testimonials and about us text. Show me the change before you save it."

As an API endpoint: Yes. Save the profile update as an endpoint in Cotlet and call it monthly from n8n, Make or a script. It still waits for your OK.

## Questions from Rightmove Plus users

**Does Rightmove Plus have an API?**

Rightmove's Real Time Data Feed and Commercial Listings API go through software providers Rightmove certifies; there is no self-serve key in Rightmove Plus (checked 26 Nov 2026). With Cotlet.dev you build your own Rightmove Plus API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/rightmove-plus

**How do I connect Rightmove Plus to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Rightmove Plus once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Rightmove Plus API key.

**Is there a way to use Claude with Rightmove Plus?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Rightmove Plus account.

**Is there a Rightmove Plus MCP server?**

Rightmove's ChatGPT app is for home hunters. Rightmove Plus has no official MCP server for your agent account. Cotlet.dev is a hosted MCP server that works in your own Rightmove Plus account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Can AI answer Rightmove enquiries for my agency?**

Yes. Your AI reads new enquiries in your signed-in Rightmove Plus account, drafts a reply for each with the property details, and sends it only after your OK.

**Can I get my Rightmove Plus lead report into a spreadsheet?**

Rightmove's feeds are for listing upload through your software provider, not for your own reports (checked 26 Nov 2026). Your AI reads the lead and market share reports in Rightmove Plus and puts the numbers in a sheet.

## Find it on

- [Rightmove Plus on Cotlet.dev](https://cotlet.dev/integrations/mcp/rightmove-plus?utm_source=github&utm_medium=readme&utm_campaign=rightmove-plus&utm_content=find)
- [PyPI package rightmove-plus-mcp](https://pypi.org/project/rightmove-plus-mcp/)
- [Odel](https://odel.app/modules/cotlet/rightmove-plus)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/rightmove-plus/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/rightmove-plus?utm_source=github&utm_medium=readme&utm_campaign=rightmove-plus

Start free: https://cotlet.dev/signup?app=rightmove-plus&utm_source=github&utm_medium=readme&utm_campaign=rightmove-plus
