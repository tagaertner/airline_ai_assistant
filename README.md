# FlightAI Assistant

A simple airline customer service chatbot built with OpenAI and Gradio. 

## What it does

- Answers customer questions in short, one-sentence replies
- Looks up return ticket prices for London, Paris, Tokyo, and Berlin
- Creates a mock flight booking when the customer confirms
- Reads every reply out loud with OpenAI text-to-speech

## How it works

The app uses OpenAI **tool calling**. The model decides when it needs a tool, and the app runs the matching Python function:

| Tool | What it does |
|------|--------------|
| `get_ticket_price` | Returns the price for a destination city |
| `get_booking` | Returns a booking confirmation message |

The tool result is sent back to the model, which writes the final answer for the customer.

## Tech stack

- Python
- OpenAI API (`gpt-4o-mini`, `tts-1`)
- Gradio (chat UI)
- pydub (audio playback)

## Setup

1. Install the dependencies:

   ```bash
   pip install openai python-dotenv gradio pillow pydub
   ```

2. Install **ffmpeg**, which pydub needs to play audio:

   ```bash
   # macOS
   brew install ffmpeg
   ```

3. Create a `.env` file in the project folder:

   ```
   OPENAI_API_KEY=your-key-here
   ```

4. Run the app:

   ```bash
   python app.py
   ```

   The chat window opens in your browser.

## Notes

- Prices and bookings are hardcoded for demo purposes. No real bookings are made.
- Image generation with DALL-E 3 is included but turned off (commented out).

## Ideas for next steps

- Translate replies into another language
- Add speech-to-text so customers can talk to the assistant
