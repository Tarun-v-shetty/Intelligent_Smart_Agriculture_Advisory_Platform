# API Key Configuration

To enable AI features (disease detection and fertilizer recommendation), you need to configure your Google AI API key.

## Steps to Add Your API Key

1. **Get your API key**:
   - Visit https://aistudio.google.com/apikey
   - Sign in with your Google account
   - Create a new API key

2. **Create environment file**:
   - In the project root directory, create a file named `.env.local`
   - Add your API key to this file:
     ```
     GOOGLE_GENAI_API_KEY=your_actual_api_key_here
     ```
   - Replace `your_actual_api_key_here` with your actual API key

3. **Install Genkit packages** (if not already installed):
   ```bash
   npm install @genkit-ai/core @genkit-ai/googleai
   ```

4. **Restart the development server**:
   - Stop the current server (Ctrl+C)
   - Run `npm run dev` again

## Important Notes

- The `.env.local` file is automatically ignored by git (it's in `.gitignore`)
- Never commit your API key to version control
- The API key is only used on the server side for security

## Example `.env.local` file:

```
GOOGLE_GENAI_API_KEY=AIzaSyExample1234567890abcdefghijklmnop
```

After adding your API key and installing the packages, the AI features will work automatically!

