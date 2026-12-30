# MemberArea for Claude

MemberArea is a platform for memberships, online courses and communities. This plugin connects Claude to your own MemberArea workspace and adds four ready-made workflows for the people who run it.

## What you can ask

| Workflow | What it does | Example |
| - | - | - |
| Weekly report | Compares the last seven full days with the seven days before: members, revenue, subscriptions and community activity | "How did my week go?" |
| Inactive members | Finds members who have not logged in for a while, sorts them by course progress and drafts a message for each group | "Who has not logged in for 30 days?" |
| Member support | Finds out why a member cannot open a course and gives or removes access after you agree | "Anna cannot open her course. What is wrong?" |
| Community post | Writes a post or a reply in the tone of your community and publishes it after you agree | "Write a post about our event on Friday." |

You can also ask your own questions about members, contacts, courses, events, orders, subscriptions, affiliate commissions and community activity. Claude answers in the language you write in.

## What you need

- A MemberArea workspace on a plan that includes the API
- An admin account in that workspace

## Connect your workspace

1. Install the plugin and open the MemberArea connector in Claude.
2. Sign in with your MemberArea admin account.
3. Choose the workspace, check the permissions and press "Allow access".

The connection belongs to your account and to the workspace you chose. The [setup guide](https://help.memberarea.io/articles/connect-claude-to-your-memberarea) shows each step.

## What Claude can change

Claude can give or remove access to a course, publish a post and reply to a post. The workflows show you the exact change first and wait for your yes. A published post appears under your name right away, and your community gets the usual notifications.

The plugin never sends messages to your members. Drafts stay in the conversation until you use them.

## Data

The plugin itself consists of text instructions. It runs no scripts, stores nothing and contacts one server: `https://app.memberarea.io/mcp`.

When you ask a question, MemberArea sends the data needed for the answer to Claude. Depending on your question and the permissions you gave, this can include names, email addresses, course progress, orders and community posts of your members. You decide on this connection and are responsible for informing your members. Details are in the [MemberArea privacy policy](https://memberarea.io/legal/privacy-policy).

## Disconnect

Open Settings, Integrations, Claude in your MemberArea workspace and press "Disconnect". Access ends immediately, and nothing in your workspace is deleted. You can also remove the connector in Claude.

## Support

Guides and contact: [help.memberarea.io](https://help.memberarea.io)

## License

MIT, see [LICENSE](LICENSE).
