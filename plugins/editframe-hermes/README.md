# Editframe

Create editable videos, animate graphics, and cut footage with an AI assistant. Preview changes before exporting an MP4. This plugin adds a hosted MCP connection and an editing skill. It doesn't install a local renderer or read local files.

[Setup by app](https://editframe.com/mcp) · [Privacy](https://editframe.com/privacy) · [Support](https://editframe.com/support)

## Connect

Install the plugin in your client and sign in to Editframe when prompted. Review your organization and the permissions before connecting. If you already added the Editframe server manually, use just one connection to avoid duplicate tools.

For manual setup, add the remote server `https://editframe.com/v2/agent/mcp` using Streamable HTTP with OAuth. Never paste a key or sign-in code into a conversation.

## Try it

Ask your assistant to confirm your Editframe workspace, then send one of these prompts.

- Create an editable vertical launch video from the Orbit starter. Show me the preview without exporting.
- Animate my quarterly numbers as a motion graphic. Keep the figures exact and show me the preview.
- Find my recording in Editframe and help me add a title and a close-up. Ask which clip if unclear.

Ask for a change to the preview, such as “Pause on the end card for one extra second.” If the player doesn't appear in chat, open the editor link. Exports require access and consume render time. Review the exact version before requesting an export.

If tools are missing, restart the conversation and check the server's sign-in status. To disconnect, remove the plugin and revoke its access in Editframe.

## License

The public plugin bundle, including its catalog, configuration, documentation, and skills, is distributed under the [MIT License](LICENSE). The hosted service, SDK, CLI, and renderer retain their own terms. This license does not grant trademark rights.

## Hermes sign-in

Enable the plugin, then run `hermes mcp add editframe --url https://editframe.com/v2/agent/mcp --auth oauth` in a terminal. Sign in to Editframe and choose your workspace. If you already configured this server as `editframe`, use `hermes mcp login editframe` instead.

Hermes stores the OAuth connection in your profile. Requested edits and media references go to Editframe over HTTPS. Tools can read and change projects or start exports that consume your plan allowance. The plugin contains no executable code and starts no local background process.
