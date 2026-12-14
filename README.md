# TempMailg MCP: Temp Mail MCP Server

Connect [TempMailg](https://tempmailg.com/) to a compatible AI assistant or editor. Use temporary email inboxes to test signup flows, email delivery, and notifications in apps you own or are authorized to test.

**[Open the MCP dashboard](https://tempmailg.com/mcp)** · **[Read the setup docs](https://tempmailg.com/temp-mail-api-docs?tab=mcp)** · **[Compare plans](https://tempmailg.com/premium)**

TempMailg hosts this remote **Model Context Protocol (MCP)** server. This repository is a setup guide, not a self-hosted server or an SDK.

## Supported mailbox types

| Mailbox | What you can use it for |
| --- | --- |
| **Standard Temporary Email** | Create a disposable address and receive test messages in a TempMailg inbox. |
| **Gmail Alias** | Create a temporary Gmail alias and check messages received through it. This does not create a new Gmail account. |
| **Outlook / Hotmail Alias** | Create a temporary Outlook or Hotmail alias and check its authorized inbox. This does not create a new Microsoft account. |

You need a verified TempMailg account on an MCP-enabled plan. Mailbox types, tools, and limits depend on your plan, client, workspace settings, and the access you grant.

## Quick start

1. Open the [MCP Server dashboard](https://tempmailg.com/mcp) and check access for your plan.
2. In your client, add a remote MCP server named **TempMailg**. Select **Streamable HTTP** and **OAuth**, then enter the endpoint below.
3. Complete sign-in in the TempMailg browser window. Review the permissions, select the mailboxes you want this client to access, and authorize the connection.
4. In the client, ask **“Show my remaining TempMailg MCP quota.”** This read-only check uses `check_usage` without opening an inbox or creating a mailbox.

**Server endpoint** (for your MCP client):

```text
https://mcp.tempmailg.com/mcp
```

### Client setup examples

**Claude Code**

```bash
claude mcp add --transport http tempmailg https://mcp.tempmailg.com/mcp
```

In Claude Code, open `/mcp`, select `tempmailg`, and complete browser sign-in.

**VS Code with GitHub Copilot**

In the Command Palette, choose **MCP: Add Server → HTTP**. Enter the endpoint, name the server `tempmailg`, and complete OAuth when prompted.

For **ChatGPT, Codex, Cursor, Claude Desktop**, and other supported clients, see the [client-specific setup instructions](https://tempmailg.com/temp-mail-api-docs?tab=mcp). Managed workspaces may restrict custom MCP connections.

## Example: test a signup email

1. Ask: **“Create a Standard temporary mailbox for this signup test.”**
2. Use that address in the signup flow of your own test app.
3. Ask: **“Wait for an email with the subject ‘Welcome to Demo App’ in this mailbox.”**
4. Check the returned sender and subject against your expected test result. Open the full message only if you need it and have granted that permission.

## Capabilities

- **Mailboxes:** List permitted mailboxes and domains, create addresses, and check available lifetime extensions.
- **Inbox:** List, search, read, or wait for messages. Search covers the available inbox snapshot, not necessarily the whole mailbox history.
- **Attachments and verification:** Eligible connections can request a signed browser link for an attachment or access verification details when explicitly permitted. Keep links and codes private.
- **Outbound email:** Eligible plans can compose, reply, and forward. Review the details before approving a send in TempMailg.
- **Account:** Check usage and available quotas. Subscription lookup is read-only.

## Permissions and troubleshooting

- Start with the least access you need. Keep passwords, API keys, tokens, mailbox PINs, and customer email content out of GitHub and client config files.
- Some actions, such as sending or deleting, require separate approval. PIN-protected mailboxes have additional access checks.
- If sign-in expires, reconnect using OAuth. If tools are missing, check the plan, granted permissions, and workspace policy. If the server returns a retry interval, wait before retrying.
- Revoke access from the [MCP dashboard](https://tempmailg.com/mcp) when you no longer need the connection.

**[Visit TempMailg](https://tempmailg.com/)** · **[MCP documentation](https://tempmailg.com/temp-mail-api-docs?tab=mcp)** · **[Contact support](https://tempmailg.com/contact)**
