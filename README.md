# Class to PDF

Paste a YouTube class link and get **every question from the class** as a PDF, with options, answers, explanations and timestamps, plus short notes and a revision map.

**Open the app:** https://maheshsurada9434.github.io/Notes-revise-map-with-Youtube-video-to-pdf/

## What you get

- **Every question** asked, shown or solved in the video, in order, with its options, the answer, how it was solved, the exam and year when the teacher mentions it, and a link to the exact moment in the video.
- **Answers your way**: under each question, as a practice sheet with an answer key at the end, or no answers at all.
- **Notes** grouped by topic, with key terms.
- **Revision map**: the main topic with its branches on one page.
- **PDF in English, Hindi, Hinglish** or the same language as the class.
- **Long classes**: enter the class length (for example `2:30`) and the video is read in 40-minute parts so no question is dropped.
- **Recent PDFs** are kept in your browser so you can open them again without waiting.

## How it works

The app sends the YouTube link to **Google Gemini**, which watches the video itself (picture and sound, so questions written on screen are caught too). Gemini sends back the questions, notes and map, and the app lays them out as a printable page. **Download PDF** opens your browser's print window: choose **Save as PDF**.

## The free Gemini key

The app uses your own free key, so there is no cost and no sign-up here:

1. Open [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and sign in with Google.
2. Tap **Create API key** and copy it.
3. In the app, tap **Gemini key**, paste it and save. The newest suitable model is picked automatically.

The key is stored only in your browser and is sent only to Google. Google's free tier currently allows about 8 hours of YouTube video a day; only public videos work (not private or unlisted).

## Good to know

- AI can make mistakes. Answers the class did not give are marked "solved by AI": check them.
- Very long classes without a length entered may be cut short; enter the length to read them in parts.
- Everything runs in your browser. There is no server and no database.

## Credits

Made by **[Mahesh Surada](https://github.com/maheshsurada9434)**. Video reading by Google Gemini.
