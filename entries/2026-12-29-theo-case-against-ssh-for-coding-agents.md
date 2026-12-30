# Theo's case against SSH for working with coding agents: terminal redraws, keystroke round trips, and local rendering or Mosh

**X post:** https://x.com/theo/status/2138014122327544253  
**Author:** Theo (@theo), full-time CEO of t3dotcodes, per the X bio · posted 2026-12-29 (UTC) · 1,201 likes, 70 replies  
**Source:** the post, the quoted post, replies, the YouTube video "The Case Against SSH" (https://www.youtube.com/watch?v=iG5mGnMM0zc), and public summaries of that video (https://coretakes.com/videos/iG5mGnMM0zc and https://www.alcreon.com/podcast-digest/the-case-against-ssh)

## What it is
Theo, writing as @theo, shares a 22-minute video arguing that people should stop using SSH to work with coding agents in a terminal. The post quotes his earlier note that the video had gone live and that half the comments were trying to explain why he was wrong. In that quoted post he says he was on an airplane with poor wifi, tried typing into the terminal of one of his servers over SSH, and saw more than three seconds of lag from key press to the character appearing on screen.

The video, titled "The Case Against SSH" and published on December 29, 2026, asks whether SSH still has a place now that agents do most of the coding. Public summaries of the video say he separates the protocol from the interface: SSH can still be a good protocol, and agents can still use it, but he treats a remote terminal as a poor interface for a person steering agents. The closing distinction reported by Core Takes is that SSH is a good protocol and a bad interface for working with agents.

The technical complaint is about how terminals draw. Summaries say SSH encrypts and forwards terminal escape sequences over TCP, with no differential compression. A terminal app that redraws often, such as a loading spinner, can send a full redraw of ANSI sequences many times a second. Alcreon reports a figure of 5 to 20 kilobytes of ANSI per frame for a full redraw at 60 frames a second, adding up to megabytes per second, and says Jared, a T3 Code developer, cut a spinner from 60 frames a second to 10 and saw bandwidth fall by about 60 times. Core Takes describes the same spinner point as megabytes of data per second.

The second complaint is latency on each keystroke. Every key press has to reach the remote machine and come back before it appears, so a lost packet on a weak connection shows up as frozen or sticky input. That matches the airplane example in the quoted post.

Summaries also say he criticised remote features in Claude Code and Codex for resending thread data and redrawing from scratch, and that he accepts this pushes some developers toward SSH. A robotics engineer in the discussion treated SSH as suited to low-bandwidth field work; the reply reported in the summary is that T3 Code works on a weak cellular signal.

For people who want to stay in a terminal, the video recommends Mosh, which uses UDP and copes better with packet loss, sleep and dropped connections, paired with tmux for scrollback. The preferred alternative is a client that renders locally and syncs state. Corey Quinn's point, as reported, is that T3 Code renders the interface locally and syncs state, and that this can also run through an SSH tunnel. Theo agrees that the tunnel is not the issue; constantly redrawing the screen over SSH is. Alcreon says he claims T3 Code uses less than a hundredth of the bandwidth of three remote Claude Code sessions. The last part of the video includes messages from people who switched to T3 Code. Theo builds T3 Code, which the summaries note as context for that recommendation.

Replies split between people who want a local interface, people who suggest Mosh, and people who say SSH itself is fine and the complaint is about terminal interfaces over a bad link. One reply says a lightweight mobile interface to an agent running on local hardware should keep making progress if the connection drops.

## Thread highlights
> **@theo:** Anyways here's a 22 minute video about why you should stop using SSH to work with your agents in a terminal

> **@theo:** My "why ssh sucks" video just went live and half the comments are trying to explain why I'm wrong. Meanwhile, I'm on an airplane with shit wifi. I just tried typing into the terminal of one of my servers over SSH. 3+ seconds of lag from key press to shown on screen.

> **@theo:** "ssh isn't bad it just doesn't work on WiFi"

> **@ThePrimeagen:** This is why i always put something in the middle

> **@yagudaev:** Basically TUI sucks as a renderer locally because of the crazy redraw of characters. It doubly sucks when you put it on a network because of the round trip per packet you need to do. Remote TUI is server rendered. Makes sense

> **@StalkergJp:** SSH is good, but UI over SSH is sucks. So, you are right if we will avoid clickbait.

> **@AndrewAnaCY:** For me the ideal setup is an agent running locally on my own hardware with a lightweight mobile interface. If my connection drops for ten minutes I'd still like to come back to ten minutes of progress.

> **@samba_drome:** just use mosh its udp over ssh, was built for shitty wifi

## Implications
- **General 3D and game dev:** not discussed directly. The same split applies to remote editor or engine sessions driven from a laptop or phone on a weak link: a locally rendered view that syncs state is less sensitive to redraw traffic than a remote terminal UI.
- **Blender/Unity:** not discussed. A remote Blender or Unity session is usually a pixel stream or a local app, not an SSH terminal, so the specific ANSI redraw cost does not carry over unchanged.
- **Agent workflows:** the practical claim is that a person checking on agents from a plane, a phone or bad wifi should not have to type into a remote terminal. A local-render client, or Mosh if the terminal stays, avoids paying a round trip and a full redraw for every update. SSH can remain the transport or the way an agent reaches a machine.
- **Model compression:** not discussed. The bandwidth figures are about terminal redraws, not model weights.
- **Experiment:** on a throttled connection, time keystroke-to-screen delay while an agent terminal UI is updating over SSH, then repeat the same check in Mosh and in a client that renders locally, and compare bytes transferred while a spinner is on screen.

## Tags
`ssh` `mosh` `agents` `coding-agents` `terminals` `remote-development` `t3-code` `latency` `agent-workflow`
