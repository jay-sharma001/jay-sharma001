<img src="assets/eclipse.gif" width="100%" alt="Jay Sharma watches a solar eclipse above the mountains. Cybersecurity, networks and systems.">

I’m **Jay Sharma**, a computer science student in Mathura, India. I build simulations around two kinds of decisions — the ones people make under pressure and the ones computers make in milliseconds.

[LinkedIn](https://www.linkedin.com/in/jay-sharma-1a11882b5/) · [DEV Community](https://dev.to/jay_sharma_87206b67c3ed8d) · [Medium](https://medium.com/@jaysharma99978)

## Try a decision

[![PhisPlay — a voice waveform becomes a face. Enter the cybersecurity museum.](assets/familiar-voice.gif)](https://phisplay.vercel.app/)

A new number calls. It sounds exactly like your friend. *“I need ₹2,000 now. Please don’t tell anyone.”* **What’s your next move?**

<details>
<summary>Ask the caller to send a voice note</summary>

The voice note sounds right, too. But both samples came from the same person, and a cloned voice can sound convincing twice. Pause and call your friend on a number you already trust.

</details>
<details>
<summary>Hang up and call the number already in your contacts</summary>

Your friend picks up. They never called. Using a number you already had gave you an independent way to check the story.

</details>

[**Play PhisPlay**](https://phisplay.vercel.app/) · [Source code](https://github.com/jay-sharma001/PHISPLAY)

---

[![Packet Pulse — signals travel across a globe. Open the networking lab.](assets/packet-routes.gif)](https://packet-pulse-psi.vercel.app/)

A packet is heading to `10.4.7.23`. Two routes match. **Which one does the router use?**

<details>
<summary>Route A — <code>10.4.0.0/16</code></summary>

This route covers every address beginning with `10.4`. It works if the narrower route disappears. With both routes available, the router chooses the more specific match.

</details>
<details>
<summary>Route B — <code>10.4.7.0/24</code></summary>

Exactly. This route matches the first 24 bits of the destination, compared with 16 for Route A. That rule is called **longest prefix match**. Change the destination to `10.4.8.23` and Route A wins.

</details>

[**Launch Packet Pulse**](https://packet-pulse-psi.vercel.app/) · [Source code](https://github.com/jay-sharma001/packet-pulse)

## More experiments

- [**Kernel Pulse**](https://github.com/jay-sharma001/kernel-pulse) — Watch processes compete for CPU time and memory.
- [**Reverty**](https://github.com/jay-sharma001/Reverty) — See how much you remember when the rules change mid-game.
- [**ModelForge Studio**](https://github.com/jay-sharma001/modelforge-studio) — Train a decision tree and follow a prediction from root to leaf.

<details>
<summary>How I build these projects</summary>

I use AI-assisted development to turn computer science concepts into experiments. PhisPlay uses React and TypeScript, Packet Pulse runs its network simulation in the browser, and ModelForge Studio uses Python, Streamlit and scikit-learn.

</details>
