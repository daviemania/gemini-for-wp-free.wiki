
**Requirements:**

*   WordPress 6.0+
*   PHP 7.4+
*   AI Engine WP plugin (for MCP endpoint functionality)
*   **Gemini AI Toolkit** (required for premium features - see Installation section)
*   Node.js 18+ (for AI Toolkit features)

== Installation ==

**Step 1: Install the Plugin**

1. Upload the plugin ZIP to WP Admin → Plugins → Add New → Upload Plugin.
2. Click "Install Now" and then "Activate Plugin".
3. Connect with Freemius when prompted (or skip for free features only).

**Step 2: Install Required Gemini AI Toolkit**

⚠️ **IMPORTANT:** Premium AI features require the separate Gemini AI Toolkit to be installed.

1. Open your terminal/command prompt
2. Navigate to your WordPress content directory:
   ```
   cd /path/to/wordpress/wp-content/
   ```
3. Clone the toolkit (must be named `gemini-ai-toolkit`):
   ```
   git clone https://github.com/daviemania/gemini-for-wp-free.git gemini-ai-toolkit
   ```
4. Install toolkit dependencies:
   ```
   cd gemini-ai-toolkit
   npm install
   ```
5. Verify installation: The toolkit must be located at `wp-content/gemini-ai-toolkit/`

**Step 3: Activate Premium Features (Optional)**

1. Visit https://maniainc.com/gemini-mcp-tools-plugin to view plans
2. Purchase a license and receive your license key
3. Enter your license key in WordPress under Plugins → Gemini MCP Tools
4. Premium AI tools will now be available

**Developer Mode (Optional - wp-config.php):**

```php
define( 'WP_FS__DEV_MODE', true );
define( 'WP_FS__SKIP_EMAIL_ACTIVATION', true );
define( 'WP_FS__gemini-for-wp_SECRET_KEY', 'your_secret_key' );
```