# Dreamhouse FM

**A playable emotional interior design simulator where players shape how spaces make people feel instead of simply decorating rooms.**

---

## Core Concept

Design environments around **emotional outcomes**, not aesthetics.

Players receive scenarios like:
> "Design a bedroom that helps someone recover from burnout."

The simulation models:
- lighting psychology
- sound
- clutter
- materiality
- spatial flow
- memory association

Instead of numerical scoring, you get **qualitative emotional feedback**:
> "This room feels emotionally distant. The lighting increases tension. The lack of soft textures reduces vulnerability."

---

## Current Status: MVP Spike (May 9, 2026)

**Goal:** Test if the core emotional analysis loop feels meaningful.

**What's built:**
- Single scenario: Burnout Recovery Bedroom
- Basic 3D room (Three.js)
- Lighting controls (warmth, intensity)
- Material/color/sound selectors
- Simulated emotional analysis engine (placeholder for Claude API)

**What's next (May 10):**
- Integrate real Claude API for analysis
- Add furniture drag/drop
- Test with real users
- Iterate on feedback quality

---

## How to Run (MVP)

1. Open `src/index.html` in a browser
2. Adjust lighting, materials, colors, sound
3. Click "Analyze Space"
4. Read emotional feedback
5. Iterate

*Note: Current version uses simulated AI feedback. Claude integration coming in next build.*

---

## Scenarios

### 1. Burnout Recovery Bedroom (Current)
**Character:** Morgan Chen, 34, product designer on medical leave  
**Challenge:** Create a space that reduces overwhelm, builds emotional safety, and permits rest without guilt

### Future Scenarios:
- Design a café that encourages strangers to talk
- Create a studio for a blocked creative
- Build a home office for someone with ADHD
- Design a bedroom for a grieving character

---

## Technical Stack

### Frontend
- **Three.js** (3D room rendering)
- **Vanilla JS** (lightweight, no framework for MVP)
- **CSS Grid** (layout)

### AI Layer (Next Build)
- **Claude API** (Sonnet for emotional analysis)
- **OpenClaw subagents** (scenario narration, behavioral simulation)

### Future Additions:
- **Tone.js** (procedural ambient soundscapes)
- **React Three Fiber** (if complexity increases)
- **Framer Motion** (smooth UI transitions)

---

## Design Principles

**Avoid:**
- Gamified scoring
- Cluttered interfaces
- Optimization mechanics
- Fast interactions

**Prioritize:**
- Tactile controls
- Cinematic pacing
- Emotional feedback over numbers
- Slowness (design is contemplative)
- Atmosphere

---

## File Structure

```
dreamhouse-fm/
├── README.md
├── scenarios/
│   └── burnout-recovery.md       # Character profile + evaluation framework
├── prompts/
│   └── emotional-analysis.md     # Claude prompt system
├── src/
│   ├── index.html                # Main UI
│   └── app.js                    # Three.js scene + analysis logic
└── assets/                       # (future: 3D models, textures, sound)
```

---

## Success Criteria

**The MVP works if:**
1. Players change their design choices based on emotional feedback
2. The feedback feels educational, not prescriptive
3. People say "I never thought about design this way"

**It fails if:**
- Feedback feels generic or algorithmic
- Players optimize for scores instead of exploring
- The emotional analysis doesn't teach anything new

---

## Substack Tie-In

Every scenario = one long-form post:

1. **"I Built a Game About How Spaces Make You Feel"** (launch post)
2. **"What Interior Design Games Get Wrong"** (critique)
3. **"Designing for Emotional Outcomes, Not Aesthetics"** (methodology)
4. **"How AI Understands Atmosphere"** (technical)
5. **"The Psychology of Lighting, Clutter, and Memory"** (behavioral science)

---

## Revenue Paths

### Short-Term
- Free web demo (3 scenarios)
- Patreon for early access ($5/month)

### Long-Term
- Premium scenario packs ($10-15)
- Therapy/wellness licensing
- Architecture school educational use
- Corporate wellness programs
- Conference talks + consulting

---

## Next Steps (May 10)

1. **Integrate Claude API** (replace simulated feedback)
2. **Add furniture placement** (drag/drop basic objects)
3. **Playtest with 3-5 people** (capture initial reactions)
4. **Refine feedback prompts** (iterate on tone/depth)
5. **Write launch Substack post** (announce the experiment)

---

**Built by Amber Heinbockel**  
**Agent collaboration: Ada (OpenClaw)**  
**May 2026**

---

_"Beautiful spaces and emotionally healing spaces are not always the same thing."_
