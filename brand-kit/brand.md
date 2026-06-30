---
# ============================================================================
# BRAND KIT — your custom design system
# ============================================================================
# Fill in the fields you care about and delete the rest. Anything you leave
# blank or remove, the skill fills using its own design PRINCIPLES (anti-AI-slop
# taste, fixed 1920×1080 stage, density modes, animation craft) — it never
# invents a competing brand on top of yours.
#
# This file is the "specs" path. You can ALSO drop real files into
# brand-kit/assets/ (fonts, backgrounds, logos) — see brand-kit/README.md.
# When both exist, files win for that asset and these specs describe how to use
# them. Set `active: true` to turn the brand kit on.
# ============================================================================

active: false                      # set true to make the skill use this brand
name: "My Brand"                   # appears only where real deck chrome is wanted
mode: "default"                    # default = prefer this brand but keep the
                                   #   built-in library as alternatives
                                   # only    = use ONLY this brand for every deck
scheme: "light"                    # light | dark | mixed
density_default: "low"             # low (speaker-led) | high (reading-first)

# --- FONTS ------------------------------------------------------------------
# source: google | fontshare | local
# For local fonts, drop the file in brand-kit/assets/fonts/ and put the filename
# in `file`. The skill writes the @font-face and embeds/ships the file.
fonts:
  display:                         # headlines, cover titles, big numbers
    family: ""                     # e.g. "Clash Display"
    source: "google"
    weights: [600, 700]
    file: ""                       # e.g. "ClashDisplay-Bold.woff2" (local only)
  body:                            # paragraphs, lists, captions
    family: ""
    source: "google"
    weights: [400, 500]
    file: ""
  accent:                          # optional: quotes / script / mono flourish
    family: ""
    source: ""
    weights: []
    file: ""

# --- COLORS -----------------------------------------------------------------
# Any subset is fine. These become :root CSS variables in every deck.
colors:
  bg: ""                           # canvas, e.g. "#fdfae7"
  bg-gradient: ""                  # optional, e.g. "linear-gradient(135deg,#111,#222)"
  text: ""                         # primary text, e.g. "#111111"
  text-muted: ""                   # secondary text
  primary: ""                      # main accent (one strong commitment beats many)
  accent-2: ""                     # optional secondary accent
  positive: ""                     # optional, e.g. "#059669"
  negative: ""                     # optional, e.g. "#dc2626"

# --- BACKGROUNDS ------------------------------------------------------------
# treatment: solid | gradient | pattern | image
#   solid/gradient/pattern -> CSS only (preferred, keeps decks self-contained)
#   image -> drop files in brand-kit/assets/backgrounds/ and name them below.
#            The skill base64-embeds them (single-file deck) or ships alongside.
backgrounds:
  treatment: "solid"
  cover_image: ""                  # e.g. "cover-bg.jpg" (in assets/backgrounds/)
  content_image: ""                # background for content slides, if any
  closing_image: ""
  overlay: ""                      # e.g. "rgba(0,0,0,0.45)" for legibility over photos
  notes: ""                        # free-text: gradients, grain, geometric patterns…

# --- LAYOUT -----------------------------------------------------------------
# Describe where things sit. Leave blank to let the skill choose tastefully.
layout:
  title_position: ""               # e.g. "bottom-left" | "centered" | "top-left"
  nav_position: ""                 # e.g. "bottom-right"
  page_number: ""                  # e.g. "bottom-left" | "none"
  slide_header: ""                 # e.g. "eyebrow left + tag pill right"
  card_style: ""                   # e.g. "soft tinted, 14px radius, no shadow"
  corner_radius: ""                # e.g. "14px" | "0 (sharp)" | "pill"
  signature_elements: ""           # the 1-2 devices that make decks recognizable
                                   #   e.g. "thin accent rule above titles; dot grid on cover"

# --- LOGO -------------------------------------------------------------------
logo:
  file: ""                         # e.g. "logo.svg" (in assets/logos/)
  placement: ""                    # e.g. "title + closing slides, top-left"

# --- VOICE / GUARDRAILS -----------------------------------------------------
voice: ""                          # tone of copy, if the skill writes any
do: ""                             # brand do's, free text
dont: ""                           # brand don'ts (fonts/colors to never use)
---

## Notes (free text)

Anything that doesn't fit the fields above — reference links, the feeling you're
after, examples of decks/sites you like, accessibility requirements — write it
here in plain prose. The skill reads this whole file.
