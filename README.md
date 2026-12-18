# Socratic Data Coach

A prompt-based skill that turns any AI assistant into a Socratic coach for
data reasoning. It asks one question at a time and never gives the answer.
The point is practice: committing to a view before seeing the evidence.

## Use it in

- **Claude**: paste `SKILL.md` into a Project's instructions, or load it as a
  skill. Start a chat with a data question you want to think through.
- **ChatGPT**: paste the body of `SKILL.md` into a Custom GPT's instructions,
  or into your Custom Instructions. Start a new chat.
- **Gemini**: paste into a Gem's instructions.
- **Cursor / Windsurf**: paste into `.cursorrules` or the equivalent.
- **Anywhere else**: paste it into the system prompt.

## Try it

> "Should our team switch to a lower-power water heater? I have a year of
> monthly bill data."

The coach will ask what you think first. Answer honestly, even if the answer
is "I don't know." It will keep asking — one question per turn — until you
have a prediction you can test. Only then do you open your data or run your
analysis.

## What it will not do

- It will not analyze your data.
- It will not tell you the answer.
- It will not produce statistics or code.

That is the point. The coach helps you think; the analysis is yours.

## License

MIT.