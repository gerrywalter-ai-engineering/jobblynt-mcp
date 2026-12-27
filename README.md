# JobBlynt MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-gerrywalter-ai-engineering-jobblynt-mcp-715cbf0e/badge.svg)](https://www.tensorblock.co/mcp/servers/github-gerrywalter-ai-engineering-jobblynt-mcp-715cbf0e)


Connect an AI assistant to your [JobBlynt](https://jobblynt.com/) account. It can search jobs, check how application software reads your resume, compare the resume with a job advert and prepare application documents from facts you have confirmed.

The server is hosted. There is nothing to install, and this repository holds its documentation.

| | |
|---|---|
| Endpoint | `https://jobblynt.com/jb-auth/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with your JobBlynt account, or a personal API key |
| Tools | 27, listed below |

## Connect

**Claude (web and desktop):** Settings → Connectors → *Add custom connector*, enter the endpoint, then *Connect*.

**ChatGPT:** add a custom connector with the endpoint and choose OAuth.

**Claude Code**

```bash
claude mcp add --transport http jobblynt https://jobblynt.com/jb-auth/mcp
```

Then type `/mcp` and choose *Authenticate*.

**Cursor, VS Code and other clients, with an API key**

```json
{
  "mcpServers": {
    "jobblynt": {
      "type": "http",
      "url": "https://jobblynt.com/jb-auth/mcp",
      "headers": { "Authorization": "Bearer YOUR_JOBBLYNT_KEY" }
    }
  }
}
```

You create the key on your JobBlynt account page under *AI assistants*. A key can be read-only, and you can delete it at any time. For programs that only start local servers there is a [small bridge script](https://jobblynt.com/jobblynt/downloads/jobblynt-mcp.mjs) (Node.js 18 or newer).

## What you can ask

- "Search for operations jobs in Hamburg and score the best four against my resume."
- "How does application software read my resume, and what gets lost?"
- "Compare my resume with this job advert. Which requirements can I prove?"
- "I sent this application two weeks ago. What should I do next?"

## Tools

| Area | Tools |
|---|---|
| Account | `get_account` |
| Jobs | `search_jobs`, `get_job`, `list_saved_jobs`, `save_job`, `add_job_description`, `score_jobs` |
| Resume | `check_resume`, `get_resume_status`, `list_documents`, `get_document` |
| Tailoring | `get_tailoring_status`, `plan_tailoring`, `tailor_resume`, `get_tailored_resume`, `write_cover_letter` |
| Applications | `track_application`, `get_application`, `list_rescues`, `start_rescue`, `run_rescue_check` |
| Opportunity cases | `list_opportunity_cases`, `create_opportunity_case`, `get_opportunity_case`, `check_vacancy`, `review_opportunity_case`, `get_opportunity_fit` |

Three prompts guide longer jobs: `tailor_for_job`, `find_and_match_jobs` and `rescue_application`.

## What it does not do

- It never sends anything to an employer. You download and send your documents yourself.
- It does not invent experience. Open questions go back to you, and only confirmed facts reach a document.
- It cannot buy anything, delete your data or create further keys.

The assistant works with the limits of your plan. See the [plans](https://jobblynt.com/jobblynt/pricing/).

## More about JobBlynt

- [How the ATS resume check works](https://jobblynt.com/jobblynt/ats-resume-check/)
- [How job matching works](https://jobblynt.com/jobblynt/job-matching/)
- [Guides for resumes and applications](https://jobblynt.com/jobblynt/guides/)
- [Facts for AI assistants](https://jobblynt.com/jobblynt/for-llms/)

JobBlynt is published by [Qendryx AI Solutions](https://qendryx.com/). Questions and errors about the MCP server: please open an issue here.
