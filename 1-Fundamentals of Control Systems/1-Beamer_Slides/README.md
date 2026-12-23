# Fundamentals of Control Systems — Lecture Slides

Minimalist, iPad-friendly Beamer lecture decks (16:9, English) organized by topic for undergraduate and incoming graduate control courses. Each slide emphasizes core intuition, vector diagrams, and generous dot-grid whitespace for live iPad derivation.

## Sources Distilled
- **Ogata**, *Modern Control Engineering* (5th ed.)
- **Stefani, Shahian, Savant & Hostetter**, *Design of Feedback Control Systems* (4th ed.)
- **George Ellis**, *Control System Design Guide* (3rd ed.)

## Topic Index

| # | Slide Deck | Core Topics | Book Mapping |
|---|---|---|---|
| 01 | `01_Introduction_and_Feedback` | Feedback anatomy, open vs. closed loop, disturbance rejection, design cycle | Ogata Ch. 1; Stefani Ch. 1; Ellis Ch. 1 |
| 02 | `02_System_Modeling_and_Diagrams` | Transfer functions, physical analogies, block diagrams, Mason SFG, linearization | Ogata Ch. 2–4; Stefani Ch. 1; Ellis Ch. 2, 11, 13 |
| 03 | `03_Time_Response_and_Stability` | $s$-plane modes, 1st/2nd-order specs, Routh-Hurwitz, steady-state error & sensitivity | Ogata Ch. 5; Stefani Ch. 2–3; Ellis Ch. 2 |
| 04 | `04_Root_Locus_Analysis_and_Design` | Angle/magnitude criteria, sketching rules, pole/zero shaping, Lead/Lag design | Ogata Ch. 6; Stefani Ch. 4–5 |
| 05 | `05_Frequency_Response_and_Compensators` | Bode plots, Nyquist criterion, GM/PM, frequency-domain lead/lag & loop filters | Ogata Ch. 7; Stefani Ch. 6–7; Ellis Ch. 3, 9 |
| 06 | `06_PID_Feedforward_and_Disturbance` | PID/PI+/PDFF/PID+, ZN & open-loop tuning, anti-windup, disturbance decoupling, feed-forward | Ogata Ch. 8; Stefani Ch. 3.7; Ellis Ch. 3, 6–8 |
| 07 | `07_State_Space_Analysis` | $(A,B,C,D)$ models, canonical forms, $e^{At}$, stability, controllability & observability | Ogata Ch. 9; Stefani Ch. 8; Ellis Ch. 11 |
| 08 | `08_State_Space_Design_and_Optimal_Control` | Pole placement, integral servo, Luenberger observers, separation, LQR/LQG/LTR, $H_\infty$ | Ogata Ch. 10; Stefani Ch. 9–10; Ellis Ch. 10, 18 |
| 09 | `09_Digital_Control_and_Discretization` | Sampled-data loops, aliasing, quantization, digital delays, $z$-domain, Tustin & deadbeat | Stefani Ch. 11; Ellis Ch. 4–5 |
| 10 | `10_Practical_Motion_and_Nonlinear_Control` | Saturation/friction/backlash, encoders & servos, resonance & notch filters, cascaded loops & observers | Ellis Ch. 12, 14–18 |

## Building from Source

Requires TeX Live (`pdflatex`, `pgfplots`, `tikz`, `tcolorbox`):

```bash
pdflatex 01_Introduction_and_Feedback.tex
pdflatex 01_Introduction_and_Feedback.tex
```
