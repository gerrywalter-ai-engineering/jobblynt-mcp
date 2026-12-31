# JobBlynt MCP server

Connect an AI assistant to your [JobBlynt](https://jobblynt.com/) account. It can search jobs, check how application software reads your resume, compare the resume with a job advert and prepare application documents from facts you have confirmed.

The server is hosted. There is nothing to install. The full guide explains every tool, with a film: **[AI assistants and JobBlynt](https://jobblynt.com/jobblynt/ai-assistants-mcp/)** ([auf Deutsch](https://jobblynt.com/jobblynt/de/ki-assistenten-mcp/)).

| | |
|---|---|
| Endpoint | `https://jobblynt.com/jb-auth/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with your JobBlynt account, or a personal API key |
| Tools | 45, listed below |
| Access | read only (20 tools), read and write (42), or read, write and apply (all 45) |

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

You create the key on your JobBlynt account page under *AI assistants*. You choose what a key may do, and you can delete it at any time. For programs that only start local servers there is a [small bridge script](https://jobblynt.com/jobblynt/downloads/jobblynt-mcp.mjs) (Node.js 18 or newer).

## What you can ask

- "Search for operations jobs in Hamburg and score the best four against my resume."
- "How does application software read my resume, and what gets lost?"
- "Compare my resume with this job advert. Which requirements can I prove?"
- "I sent this application two weeks ago. What should I do next?"
- "Search the career pages of employers near me and prepare the two best openings."

## Tools

| Area | Tools |
|---|---|
| Your account | `get_account` |
| Find and keep jobs | `search_jobs`, `get_job`, `list_saved_jobs`, `save_job`, `add_job_description`, `score_jobs` |
| Search employers’ career pages | `start_career_search` \*, `get_career_search` \*, `list_career_searches` \*, `control_career_search` \*, `hide_career_job` \*, `list_employer_jobs` \* |
| Your resume and documents | `check_resume`, `get_resume_status`, `list_documents`, `get_document` |
| Tailor your resume to a job | `get_tailoring_status`, `plan_tailoring`, `tailor_resume`, `get_tailored_resume` |
| Cover letter | `write_cover_letter` |
| Prepare applications (Careers) | `list_career_applications` \*, `get_career_application` \*, `prepare_application` \*, `set_application_result` \*, `change_follow_up` \* |
| Work with Monica and the open app | `open_page` \*, `ask_monica` \*, `get_monica_order` \*, `control_monica_order` \*, `apply_with_monica` \*, `answer_monica` \*, `approve_follow_up` \* |
| Your applications | `track_application`, `get_application` |
| Opportunity cases | `list_opportunity_cases`, `create_opportunity_case`, `check_vacancy`, `review_opportunity_case`, `get_opportunity_case`, `get_opportunity_fit` |
| Rescue | `list_rescues`, `start_rescue`, `run_rescue_check` |

\* With the Essentials and Premium plans.

5 prompts guide longer jobs: `tailor_for_job`, `find_and_match_jobs`, `rescue_application`, `search_career_pages`, `prepare_my_applications`.

## What it does not do

- Nothing reaches an employer unless you chose the access "Read, write and apply" and then said yes to the exact words. With the other two kinds of access nothing can leave your account.
- It does not invent experience. Open questions go back to you, and only confirmed facts reach a document.
- It cannot buy anything, change your plan, delete your data, read your mailbox or create further keys.

The assistant works with the limits of your plan. See the [plans](https://jobblynt.com/jobblynt/pricing/).

## More about JobBlynt

- [Guide to AI assistants: connect, access, every tool](https://jobblynt.com/jobblynt/ai-assistants-mcp/)
- [KI-Assistenten verbinden, die Anleitung auf Deutsch](https://jobblynt.com/jobblynt/de/ki-assistenten-mcp/)
- [Monica and JBWhisper for training providers](https://jobblynt.com/jobblynt/ai-agent-for-training-providers/) ([für Bildungsträger](https://jobblynt.com/jobblynt/de/ki-agent-fuer-bildungstraeger/))
- [How the ATS resume check works](https://jobblynt.com/jobblynt/ats-resume-check/)
- [How job matching works](https://jobblynt.com/jobblynt/job-matching/)
- [Guides for resumes and applications](https://jobblynt.com/jobblynt/guides/)
- [Facts for AI assistants](https://jobblynt.com/jobblynt/for-llms/)

JobBlynt is published by [Qendryx AI Solutions](https://qendryx.com/). Questions and errors about the MCP server: please open an issue here.
