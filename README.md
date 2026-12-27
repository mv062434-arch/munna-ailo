# MUNNA AI — शुरुआती वेबसाइट

यह मोबाइल-फ्रेंडली हिंदी AI चैट वेबसाइट का शुरुआती प्रोजेक्ट है।

## फाइलें
- `index.html` — वेबसाइट का फ्रंटएंड
- `netlify/functions/chat.mjs` — सुरक्षित सर्वर-साइड AI अनुरोध
- `netlify.toml` — Netlify कॉन्फ़िगरेशन

## जरूरी बातें
- वेबसाइट होस्टिंग का Free tier उपलब्ध हो सकता है, लेकिन OpenAI API उपयोग मुफ्त होने की गारंटी नहीं है।
- API key को कभी `index.html` या सार्वजनिक GitHub repository में न डालें।
- सार्वजनिक रूप से खोलने से पहले usage limits, abuse protection और rate limiting लगवाएँ।
- API key और billing का प्रबंधन किसी अभिभावक/विश्वसनीय वयस्क की मदद से करें।
- मॉडल नाम बदलना हो तो Netlify environment variable `OPENAI_MODEL` सेट करें।

## Netlify पर प्रकाशित करना
1. इस ZIP को extract करें।
2. प्रोजेक्ट को अपने GitHub repository में डालें।
3. Netlify में नया site बनाकर उस repository को जोड़ें।
4. Site configuration → Environment variables में `OPENAI_API_KEY` जोड़ें।
5. चाहें तो `OPENAI_MODEL` में उपलब्ध मॉडल का नाम रखें।
6. Deploy करें।

Netlify Functions का endpoint वेबसाइट में पहले से जोड़ा गया है:
`/.netlify/functions/chat`

API key केवल server function में पढ़ी जाती है, browser code में नहीं।
