# Gemini AI Setup Guide

## 🚀 Getting Your Gemini AI API Key

### Step 1: Get Google AI Studio Access
1. Go to [Google AI Studio](https://aistudio.google.com/)
2. Sign in with your Google account
3. Click on "Get API Key" in the left sidebar
4. Create a new API key

### Step 2: Configure the API Key
1. Open `js/gemini-ai.js`
2. Find this line:
   ```javascript
   this.apiKey = 'YOUR_GEMINI_API_KEY'; // Replace with your actual API key
   ```
3. Replace `'YOUR_GEMINI_API_KEY'` with your actual API key:
   ```javascript
   this.apiKey = 'AIzaSyC...'; // Your actual API key
   ```

### Step 3: Test the Integration
1. Open the application in your browser
2. Click on the AI Assistant button (floating button in bottom right)
3. Try asking: "What are my current expenses?"
4. The AI should respond with intelligent insights about your data

## 🤖 AI Features Available

### Voice Commands
- **Add Expenses**: "Add 50 rupees for lunch"
- **Check Spending**: "Show me my expenses this month"
- **Budget Info**: "What's my budget status?"
- **Analysis**: "Analyze my spending patterns"

### Text Commands
- Ask questions about your financial data
- Get personalized budget recommendations
- Receive spending insights and tips
- Smart expense categorization

### Smart Features
- **Auto-categorization**: AI suggests categories based on descriptions
- **Amount suggestions**: Smart amount recommendations
- **Spending analysis**: Detailed insights into your patterns
- **Budget recommendations**: Personalized financial advice

## 🔧 Troubleshooting

### API Key Issues
- Make sure your API key is correctly copied
- Check that there are no extra spaces or characters
- Verify the key is active in Google AI Studio

### Voice Recognition Issues
- Ensure your browser supports speech recognition
- Check microphone permissions
- Try using text input instead

### Network Issues
- Check your internet connection
- The app will fall back to basic responses if Gemini AI is unavailable

## 💡 Usage Tips

### Best Voice Commands
- "Add [amount] rupees for [category]"
- "Show me my spending this [period]"
- "What's my budget status?"
- "Analyze my expenses"
- "Give me saving tips"

### Smart Responses
The AI will provide:
- Personalized insights based on your data
- Practical financial advice for students
- Spending pattern analysis
- Budget optimization suggestions

## 🔒 Privacy & Security

- Your API key is stored locally in your browser
- All data processing happens through Google's secure servers
- No personal financial data is stored by Google
- The AI only accesses your expense data for analysis

## 🆘 Support

If you encounter issues:
1. Check the browser console for error messages
2. Verify your API key is correct
3. Ensure you have internet connectivity
4. Try refreshing the page

## 🎯 Advanced Features

### Custom Prompts
You can ask the AI anything related to:
- Financial planning
- Budget optimization
- Spending analysis
- Money-saving tips
- Expense categorization

### Integration Benefits
- **Smarter insights**: AI analyzes your spending patterns
- **Personalized advice**: Recommendations based on your data
- **Voice convenience**: Hands-free expense tracking
- **Intelligent categorization**: Auto-suggest categories and amounts

---

**Note**: The AI features work best when you have some expense data to analyze. Start by adding a few expenses manually, then try the AI features!
