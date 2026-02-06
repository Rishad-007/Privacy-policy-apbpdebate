# Privacy Policy - APBP Debate Timer

This repository contains the privacy policy for the APBP Debate Timer mobile application, a product of Mithium.

## 🚀 Deployment

This site is ready to be deployed on Vercel. Follow these steps to deploy:

### Quick Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Rishad-007/Privacy-policy-apbpdebate)

### Manual Deployment

1. **Install Vercel CLI** (if not already installed):
   ```bash
   npm install -g vercel
   ```

2. **Deploy to Vercel**:
   ```bash
   vercel
   ```

3. Follow the prompts to complete the deployment.

### Deployment via Vercel Dashboard

1. Go to [vercel.com](https://vercel.com)
2. Sign in with your account
3. Click "Add New..." → "Project"
4. Import this GitHub repository
5. Vercel will automatically detect the configuration
6. Click "Deploy"

## 📁 Project Structure

```
.
├── index.html          # Main privacy policy page (HTML)
├── PRIVACY_POLICY.md   # Privacy policy in Markdown format
├── vercel.json         # Vercel deployment configuration
└── README.md           # This file
```

## 🛠️ Configuration

The `vercel.json` file configures the deployment:

- **Builds**: Uses `@vercel/static` to serve the static HTML file
- **Routes**: Routes all requests to `index.html`

## 📝 Local Development

To view the site locally, simply open `index.html` in your web browser:

```bash
# Using Python's built-in server
python -m http.server 8000

# Or using Node.js http-server
npx http-server
```

Then navigate to `http://localhost:8000` in your browser.

## 📄 License

This privacy policy is specific to the APBP Debate Timer application by Mithium.

## 📧 Contact

For questions about this privacy policy, contact: support@mithium.app
