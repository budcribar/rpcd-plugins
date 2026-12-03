# Remote PC Diagnostics plugins

Plugins that connect AI assistants to [Remote PC Diagnostics](https://github.com/budcribar/RemotePCDiagnostics) (RPCD), so an
assistant can check and repair the Windows PCs in your shop or family through the RPCD server at https://mcp.peakswc.com/mcp.

## Claude Code

```
/plugin marketplace add budcribar/rpcd-plugins
/plugin install rpcd@peakswc
```

Then run `/mcp`, pick **rpcd** and sign in with your shop account email. You choose what the assistant may do: read, change
settings, or fix. See [plugins/rpcd](plugins/rpcd/README.md) for what the plugin contains.

## Other assistants

Claude, ChatGPT and other apps that support remote MCP servers can connect to https://mcp.peakswc.com/mcp directly, with no plugin.

## Privacy, terms and support

- Privacy policy: https://mcp.peakswc.com/privacy
- Terms of service: https://mcp.peakswc.com/terms
- Support: https://mcp.peakswc.com/support or support@peakswc.com

## License

[MIT](LICENSE)
