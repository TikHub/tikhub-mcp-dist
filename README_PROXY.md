# TikHub MCP Client

## Quick Setup for Claude Desktop

1. **Extract this ZIP** to a folder

2. **Get your TikHub API key** from https://user.tikhub.io

3. **Configure Claude Desktop**

   Create OR Edit your Claude Desktop config file:
   - **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
   - **Mac**: `~/Library/Application Support/Claude/claude_desktop_config.json`

   **Important**: Make sure the file path in the "command" field matches where you extracted the files.

   Add this configuration:
   ```json
   {
     "mcpServers": {
       "tikhub": {
         "command": "PATH_TO_EXTRACTED_FOLDER/tikhub-mcp-proxy.exe",
         "env": {
           "TIKHUB_API_KEY": "YOUR_TIKHUB_API_KEY_HERE",
           "TIKHUB_MCP_SERVER_URL": "https://mcp.tikhub.io"
         }
       }
     }
   }
   ```

4. **Restart Claude Desktop** completely

5. **Test**: Ask Claude "Can you access TikHub MCP functions?"

## What This Gives You

- 🎵 **TikTok APIs**: User profiles, videos, comments, search, trending
- 📱 **Douyin APIs**: Full Chinese TikTok functionality
- 📕 **Xiaohongshu (Little Red Book)**: Social media data
- 📺 **Bilibili**: Video platform APIs
- ⚡ **Kuaishou**: Short video platform
- 📸 **Instagram**: Web and app APIs
- 📹 **YouTube**: Video data
- 🐦 **Twitter**: Social media APIs
- 🔴 **Reddit**: Forum data
- ❓ **Zhihu**: Q&A platform
- 🤖 **Captcha Solver**: Bypass verification
- ✉️ **Temp Mail**: Temporary email services
- **And 700+ more endpoints!**

## Security

- ✅ Your API key stays on your machine
- ✅ Only sent to TikHub's official API
- ✅ No data stored on proxy server
- ✅ Direct connection to verified endpoints

## Troubleshooting

**"No tools found"**: Check your API key and restart Claude Desktop

**"Connection failed"**: Verify the file path in your config matches the extracted location

**"Permission denied"**: On Windows, try "Run as administrator" once, then restart Claude Desktop normally

## Support

- 📧 TikHub Support: [Discord](https://discord.gg/aMEAS8Xsvz)
- 📖 Full API Documentation: https://docs.tikhub.io
- 🔑 Get API Keys: https://user.tikhub.io