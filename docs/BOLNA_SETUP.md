# Bolna setup

1. **New agent.** Agent Studio, new agent, name it "Bajaj EMI Reminder".
2. **Languages.** Agent tab: English (default) and Hindi. Languages tab: switching = "requested or auto detected".
3. **Welcome message (English).** Hello, this is Asha, an AI assistant calling from Bajaj Finance. Am I speaking with the account holder?
4. **Welcome message (Hindi).** नमस्ते, मैं आशा बोल रही हूँ, Bajaj Finance की AI assistant। क्या मेरी बात account holder से हो रही है?
5. **Prompt.** Bolna uses one shared prompt for both languages. Paste all of `prompt/system_prompt.md`, with no lines marked for translation, because the automatic Hindi used "तुम" and masculine verbs.
6. **LLM.** gpt-4.1-mini, temperature 0.1 to 0.2.
7. **English.** Speech to text: Deepgram nova-3. Keywords: loan ID, EMI, LN, Bajaj Finance. Voice: ElevenLabs flash v2.5, "Meera".
8. **Hindi.** Speech to text: Bolna Syl. Voice: ElevenLabs Turbo v2.5, "Tripti".
9. **Engine tab.** Endpointing 250 ms, linear delay 450 ms, 2 words to interrupt, user online check at 10 seconds.
10. **Call end.** Hang up on silence: 20 seconds (longer than the online check). Total call timeout: 300 seconds.
11. **Tools tab.** Write manually, three times: paste each JSON from `tools/` and replace `<CLASS_KEY>` with the class key.
12. **Human handover.** No Transfer Call tool and no phone number. The prompt (step 5) makes the agent say a person will take over, say goodbye and end the call.
13. **Hang-up prompt.** The call is complete as soon as the latest assistant message contains "goodbye" or "नमस्ते" as a farewell, or the person says bye. It is not complete while a question is open, a confirmation is pending or a tool is running.
14. **Save,** then run cases 1, 2, 4, 5 and 6 in Chat before any voice call.
