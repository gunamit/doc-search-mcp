# Doc Search MCP

A small Model Context Protocol (MCP) server that lets Claude Desktop search documents on your own computer, including Google Drive and OneDrive folders that are set up on it.

- **Reads:** PDF, Word (.docx), PowerPoint (.pptx), text, Markdown, CSV
- **Tools:** `search_documents`, `read_document`, `list_documents`
- **Read-only:** it never changes your documents and only opens files in the folders you name

## Set up on Windows

You need [Python](https://www.python.org/downloads/) 3.10 or later and Claude Desktop.

1. **Download.** On this page, choose **Code**, then **Download ZIP**. Unzip it and move the files to `C:\doc-search-mcp`, so that `doc_search_server.py` is directly inside that folder.

2. **Install.** Open PowerShell and run:

   ```
   cd C:\doc-search-mcp
   py -m venv .venv
   .venv\Scripts\python -m pip install -r requirements.txt
   ```

3. **Connect it to Claude Desktop.** Open Settings, then Developer, then Edit Config. (Menu names can change between versions.) Add this to `claude_desktop_config.json`, and keep the double backslashes:

   ```json
   {
     "mcpServers": {
       "doc-search": {
         "command": "C:\\doc-search-mcp\\.venv\\Scripts\\python.exe",
         "args": [
           "C:\\doc-search-mcp\\doc_search_server.py",
           "C:\\doc-search-mcp\\test_docs"
         ]
       }
     }
   }
   ```

   If the file already has content, keep it and add only the `mcpServers` part. If `mcpServers` is already there, add `doc-search` inside it.

4. **Restart.** Quit Claude Desktop fully, including from the system tray, and open it again.

5. **Try the samples.** The `test_docs` folder holds made-up documents. Ask Claude:

   - "List my documents using doc-search."
   - "Use doc-search to find how many vacation days Bluebird employees get."

6. **Use your own documents.** Replace the `test_docs` path in the config with your folder, then restart Claude Desktop.

## Search Google Drive or OneDrive

The server reads these through their desktop apps, as ordinary folders. It does not sign in to your cloud account or need your password.

1. Install and sign in to [Google Drive for desktop](https://support.google.com/drive/answer/10838124) or OneDrive.
2. Find the folder in File Explorer and copy its path. Yours may differ from these examples:

   | Service | Example path | In the config file |
   | --- | --- | --- |
   | Google Drive | `G:\My Drive\Documents` | `G:\\My Drive\\Documents` |
   | OneDrive | `C:\Users\YOUR_NAME\OneDrive\Documents` | `C:\\Users\\YOUR_NAME\\OneDrive\\Documents` |

3. Add each folder as its own line in `args`, with a comma between lines:

   ```json
   "args": [
     "C:\\doc-search-mcp\\doc_search_server.py",
     "G:\\My Drive\\Documents",
     "C:\\Users\\YOUR_NAME\\OneDrive\\Documents"
   ]
   ```

4. Restart Claude Desktop.

**Before you add a cloud folder:**

- **Start with a small folder, not your whole drive.** To index online-only files, the server has to open them, so your computer downloads them. This can take time and disk space.
- **Files made in Google Docs, Sheets or Slides are not searched.** On your computer they are only links to the web. Save a copy as Word, PowerPoint or PDF to include one.
- **The drive must be available when Claude Desktop starts.** If any folder in the list is missing, the server stops with "Folder not found". Open the drive app, check the path, then restart Claude Desktop.

## Running it in WSL instead

Only worth it if your documents live inside Linux. Put the files in `~/doc-search-mcp`, then in the WSL terminal:

```
cd ~/doc-search-mcp
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

Then use this in the config, with your Linux user name:

```json
{
  "mcpServers": {
    "doc-search": {
      "command": "wsl.exe",
      "args": [
        "/home/YOUR_NAME/doc-search-mcp/.venv/bin/python",
        "/home/YOUR_NAME/doc-search-mcp/doc_search_server.py",
        "/home/YOUR_NAME/documents"
      ]
    }
  }
}
```

## Good to know

- **Privacy:** the server makes no network calls, but the passages it finds go to Claude as part of your chat. Leave out folders whose contents you may not share with Claude, such as confidential work files.
- **Index:** a copy of the extracted text is kept, unencrypted, in `.doc-search` in your user folder. Delete that folder to clear it.
- **Updates:** every search checks for new, changed and deleted files first. If indexing takes more than about 20 seconds, as it can the first time with a large folder, the reply says results may be incomplete.
- **Matching:** it finds words, not meanings. Claude can retry with synonyms.
- **Not supported:** scanned PDFs without text, old `.doc` and `.ppt` files, Excel files, and files over 50 MB.

## License

[MIT](LICENSE). You can use, change and share it, and it comes with no warranty.

## About this project

A personal project by Guna Kandasamy, built with AI-assisted development (Claude).
