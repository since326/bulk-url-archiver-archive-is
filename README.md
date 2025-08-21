# Bulk URL Archiver for Archive.is

A simple, browser-based tool for batch archiving multiple URLs using [archive.is](https://archive.is). Paste a list of URLs and automatically open them all in archive.is for quick archiving.

## Features

- **Bulk Processing**: Archive multiple URLs at once (paste one URL per line)
- **Smart Validation**: Automatically validates URLs and shows count
- **Configurable Delays**: Adjustable timing between tab openings to prevent browser overload
- **Duplicate Removal**: Automatically removes duplicate URLs from your list
- **Real-time Status**: Shows progress with success/failure counts
- **No Installation**: Pure HTML/JavaScript - runs directly in your browser

## 🚨 Important: Popup Permissions Required

**This tool MUST have popup permissions enabled to work properly.** Each URL opens in a new tab, which browsers block by default.

### How to Enable Popups:

**Chrome/Edge:**
1. Click the popup blocked icon in the address bar
2. Select "Always allow pop-ups and redirects from this site"

**Firefox:**
1. Click the shield icon in the address bar
2. Turn off "Enhanced Tracking Protection" for this site
3. Or go to Settings > Privacy & Security > Permissions > Block pop-up windows > Exceptions

**Safari:**
1. Safari menu > Preferences > Websites > Pop-up Windows
2. Set this site to "Allow"

## How to Use

1. **Enable popups** for this site (see above - this is critical!)
2. Paste your URLs into the text area (one URL per line)
3. Optionally adjust the delay between opening tabs (default: 2 seconds)
4. Click "Archive URLs" or press Ctrl/Cmd + Enter
5. Each URL will open in a new tab with archive.is and automatically submit

## Technical Details

- Pure vanilla JavaScript and HTML
- No external dependencies
- Works offline (after initial load)
- Handles popup blockers gracefully with error reporting
- Validates URLs using browser's built-in URL constructor

## Limitations

- Requires popup permissions (browsers block multiple tabs by default)
- Archive.is rate limiting may apply for large batches
- Some browsers may still limit the number of simultaneous tabs

## Contributing

Feel free to submit issues and pull requests. This is a simple utility tool, so keep contributions focused on core functionality and usability.

## License

MIT License - see LICENSE file for details.

## Why This Tool?

While command-line tools and browser extensions exist for bulk archiving, this tool fills the gap for users who want:
- No installation required
- Simple paste-and-go interface  
- Archive.is specific optimization
- Cross-platform compatibility
- Immediate visual feedback

Perfect for anyone who needs to quickly archive multiple URLs without technical setup.
