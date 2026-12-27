# G2 travel

The finished build of a miniapp for the free [Mentra app](https://mentraglass.com). On smart glasses it shows live Japanese to English, turns what you say in English into Japanese to read aloud, leads you there on foot and by train, keeps your trip plan and your notes, and teaches you Japanese.

Tap the right ear to see in English what people say in Japanese, and again to stop. While the app waits for “Jarvis”, that covers the eight seconds before the tap too. After 5 minutes it ends by itself, so that it never goes on by accident. The lens counts down the last 30 seconds, and a right tap or “Jarvis, go on” gives it 5 more. English around you stays off the lens, except for English words in a Japanese sentence and any talk of peanuts. Tap the left ear to say something in English and read it aloud in Japanese. Say “Jarvis” for everything else, such as:

- “Jarvis, get me to Shibuya”: the way on foot and by train, with the line, the stops that are left, and a soft ring before yours. On foot, a small map next to that shows you, the way ahead and where you're going, and “Jarvis, hide the map” leaves the directions. “Jarvis, turn off navigation” ends it all
- “Jarvis, nearest convenience store”, “nearest bar”, “find a restroom”, “I need cash” or “where can I buy an umbrella?”: also without internet
- “Jarvis, when's the last train?” or “what station is this?”
- “Jarvis, how does Suica work?”, “how do I pay on the bus?” or “do I tip here?”: at once, also without internet
- “Jarvis, how long does it take to get to Shibuya?”, and then “take me there”
- “Jarvis, any suggestions?”, “where should we eat?” or “what's around here?”, and then “take me to number two” or “take me to that café you just showed me”
- “Jarvis, what can I say here?”: sentences for the kind of place that you are in, such as a ramen shop, a bar or a station
- “Jarvis, what did they say?”: the last 15 seconds in English
- “Jarvis, how do I ask for the check?”: the sentence to read aloud
- “Jarvis, what does sumimasen mean?”, “what do I say when they say itadakimasu?”, “what does exit look like?” or “which button is rinse on the washing machine?”: at once, also without internet
- “Jarvis, translate”: what people say in Japanese, in English, and “translate for 20 minutes” or “keep translating for the next hour” makes it last longer than the usual 5 minutes. “Translate English to Japanese”: all of your English comes in Japanese to read aloud, without a tap. “Translate both ways”: Japanese in English, and what you say to somebody Japanese the other way. “Both ways” under “Set up” makes that the usual one
- “Jarvis, what can I say to a bartender?”: sentences to read aloud
- “Jarvis, what's next today?”, “when do we have to leave?” or “where are we staying?”: at once, from your trip plan. When it's time to leave, the lens says so by itself. On the plane, “how long until we land?”
- “Jarvis, update my plan”: when your plan is a file in a private GitHub repository of yours, the app looks at it every minute while you wear the glasses, and at once when you ask. The lens says what is new
- “Jarvis, move dinner to 8”, “add golf on Friday at 10 to my plan” or “our hotel is the Hotel Kaga until Friday” changes the plan, and “undo” takes it back
- “Jarvis, tell the driver to take us to the hotel”: its Japanese name to read aloud, and the address to show. “Say it for me” reads it out loud
- “Jarvis, listen for peanuts”: the same as “translate”, with a warning on the lens and a ring of the phone when somebody says the word. “Are you still translating?” tells you until when
- “Jarvis, call 911”, “he's having an allergic reaction”, “how do I use the EpiPen?”, “he's choking” or “there's a tsunami warning”: what to do, the sentence to say, and the numbers for Japan, also without internet. You make the call yourself
- “Jarvis, ask her where she's from” or “tell the driver to turn left”: the sentence itself, to read aloud
- “Jarvis, what time is it at home?”, “split 12,400 yen three ways”, “how far is 800 meters?”, “when is sunset?”, or “how much is that in dollars?” after somebody named a price: at once, also without internet
- “Jarvis, remember our locker is number 214”
- “Jarvis, remind me at 5 to call the hotel”
- “Jarvis, write that down”: what somebody just said, as a note
- “Jarvis, what was that place they told us about this morning?”: from what was said while the glasses translated
- “Jarvis, say it for me”, and the phone speaks the Japanese on the lens. “Say it slower” is for saying it after the phone. When they only look puzzled at what you just read, “Jarvis, again” has the phone say it. When they ask “Huh?”, it comes back on the lens by itself
- “Jarvis, ring my phone”, until you say “found it”
- “Jarvis, start my speech”: a text of your own, which goes on as you read it aloud
- “Jarvis, lower screen”, “raise screen”, “move it left” or “back to normal”, and the text goes where you can read it
- “Jarvis, teach me Japanese”, “teach me hiragana”, “practice grammar”, “Jarvis, interview me” for what everybody will ask you, or “Jarvis, pretend you're a bartender”, “practice a casual conversation” or “simulate a date” for a talk to practice. “Practice the replies” is for reading aloud what the lens suggests when somebody asks you something, and “quiz me without talking” is for the plane
- “Jarvis, what have you cost me?”: what Claude and Soniox took, by day

The name can come last too: “Stop, Jarvis!” And an order can have other words than these, or come with a second one: “Jarvis, stop translating and take me to Shibuya.” You can take your time: after “Jarvis, take me to the…” it waits, and asks “Where to?” What the app doesn't know, Claude reads.

When you ask whether somebody else can eat something, as in “Jarvis, can he eat this now?”, the Japanese asks first whether there are peanuts in it. Word for word it would only ask for leave, and a yes to that says nothing about an allergy.

The glasses have no camera. For a menu, a food label or a sign, press “Read a photo” on the phone's page and take a picture. It comes in English there and on the glasses, with a warning when peanuts are on it. No warning doesn't mean that there are none. Claude reads the photo with your key, and the app doesn't keep it.

The phone knows the English of about 170,000 sentences that staff and people you meet say, so it's there as soon as they have said one. For everything else, Soniox takes a moment. An arrow “→” stands before what they ask you to do. In quiet moments Claude writes your answers to about 50 questions that strangers ask, from your plan and from what you told the app, so that they are ready when somebody does. It never does that for anything about food safety.

Nothing needs a tap. “Jarvis, translate” starts the translation, “Jarvis, next” turns the replies and pages, “Jarvis, got it” clears a peanut warning, until they name peanuts again or another dish that often has them, and “Jarvis, stop” ends what is on. Under “Set up”, a quick tilt of the head can count as a tap too.

For suggestions, the app asks a public OpenStreetMap server what there is in your block, and a second one when the first is slow. The phone also has a list of its own, with about 312,000 restaurants, bars, shops, hotels and temples all over Japan, for places without internet and for what the map doesn't know. One or two of ten may be gone by now. Claude gets the names of what is around you, but never the exact position. The places in your plan are looked up ahead of time on the map services below, so that directions there start at once, also without internet. When no map knows one, Claude looks for its address on the web once, with your key.

What the glasses translate stays on the phone as text, so that you can ask about it later. Claude gets the part that a question is about, with your key. Under “What was said” you can read it, delete it, or switch that off.

Two listen for the name, also while it translates: Mentra's English model on the phone, and, while somebody talks near the glasses, Soniox with your key. A small third one on the phone only brings the sign on the lens sooner. If nobody can hear it, the lens says so. A switch under “Set up” leaves Soniox out of it.

While nothing is going on, only the time stays on the lens, because each lit dot takes battery. Look up to see the weather and what is next today. The app writes down what each percent of the glasses' battery went into, in numbers. “Jarvis, save power” switches the lens and the microphones off, until you tap an ear or look up. About a minute after the glasses come off, it stops listening in Japanese until they are back on. When the glasses are out of reach, the phone's page says when and where it last had them. When they are connected but show nothing and hear nothing, the app tries again every half minute, and the page says how to restart them.

Soft and distant voices are made louder before the sound goes out, up to 24 times in a quiet room. On slow internet the sound goes out in less data, down to a sixth. To find out whether Soniox understands that, the app sends it a sentence once more in both ways, at most three times.

When nothing comes through for a few seconds, the app asks servers of Apple and Mentra whether there is internet, and the lens says when there is none. Common travel sentences then still come out in Japanese, even with the phone locked. For the rest, and for Japanese into English, the iPhone translates by itself. It also does that when the internet is too slow for Soniox. Under “Without internet”, load the 167 MB for that once, on Wi-Fi.

A locked iPhone falls asleep between two signals of the glasses, and “Jarvis” with it, most of all without internet. So the app asks for the phone's exact position for as long as it translates or teaches, and for a while whenever it notices that. This keeps the phone awake, and takes some of its battery.

[Install it](https://apps.mentraglass.com/open?url=https%3A%2F%2Fraw.githubusercontent.com%2FAjokin%2Fg2-app%2Fmain%2F) on a phone that has the Mentra app. It asks for your own API keys and keeps them on the phone. Twice an hour the app looks here for a newer version, and says so on the lens when there is one. It also reads `trains.json` here, a list of train lines that are shut for a while, and leaves them out of the ways it names.

The Japanese voices are the files in `voices`: for the lessons, and for every sentence that the phone knows by itself. The phone fetches them once, about 117 MB, in quiet moments after the first start, and then they work without internet too. Its list of restaurants, bars and shops is in `towns`, 8 MB, and comes the same way, with what is closest to you first. Three more lists come before them, 2.7 MB together, so that updates of the app itself stay small: the English of common sentences in `lines`, the shops of 81 chains in `shops`, and how Japanese words are read in `words`. Files of older versions stay here for phones that still run one.

It can miss or mishear words, including the names of foods. Never take it as a sign that something is safe to eat. The peanut warnings come with the translation. While that is off, somebody who says “peanuts” or asks about allergies in Japanese close by should start it, but only with internet, with your Soniox key and while the app waits for “Jarvis”, and it can miss that. So don't count on a warning while it is off, and always ask the staff.

Maps © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), © Mapbox, and Google Maps. Train data: [TrainLCD StationAPI](https://github.com/TrainLCD/StationAPI), MIT license, Copyright (c) 2019 TinyKitten. Addresses in Japanese: Geospatial Information Authority of Japan (国土地理院). Shops, restaurants, bars, hotels and ATMs without internet: [Overture Maps](https://overturemaps.org/), with places from Meta, Microsoft, AllThePlaces, PinMeTo, Uberall and Foursquare, Copyright 2024 Foursquare Labs, Inc. Weather data by [Open-Meteo.com](https://open-meteo.com/). Exchange rate by [Frankfurter](https://frankfurter.dev/). Japanese voices: VOICEVOX:四国めたん and VOICEVOX:玄野武宏. Readings of the characters: [KANJIDIC2](https://www.edrdg.org/edrdg/licence.html), © Electronic Dictionary Research and Development Group, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The Japanese coach learned to tell sounds apart from the recordings of [FLEURS](https://huggingface.co/datasets/google/fleurs), [LibriTTS-R](https://www.openslr.org/141/), [Speech Commands](https://huggingface.co/datasets/google/speech_commands) and the [Multilingual Spoken Words Corpus](https://huggingface.co/datasets/MLCommons/ml_spoken_words), all [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The small ear for “Jarvis” learned from FLEURS too, and from the computer voices of [Piper](https://github.com/rhasspy/piper), made with LibriTTS-R, [VCTK](https://datashare.ed.ac.uk/handle/10283/3443) (CC BY 4.0), [CMU ARCTIC](http://www.festvox.org/cmu_arctic/) and [L2-ARCTIC](https://psi.engr.tamu.edu/l2-arctic-corpus/) (CC BY-NC 4.0), and of [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0).

Without internet, speech is recognized with [ReazonSpeech](https://huggingface.co/reazon-research/reazonspeech-k2-v2-ja-en) (Apache 2.0) and [Silero VAD](https://github.com/snakers4/silero-vad) (MIT), and translated with the [models of Firefox](https://github.com/mozilla/translations) by Mozilla (MPL 2.0), all running in [ONNX Runtime](https://github.com/microsoft/onnxruntime) (MIT). The app loads them from their makers' own servers. How Japanese words are read comes from [IPADIC](https://github.com/taku910/mecab), shortened. Its notice is in the app's `offline.js`.
