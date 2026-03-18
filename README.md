# Endo Health Blog Header Generator

My submission for the Endo Health AI Solutions Engineer challenge.

## The problem

Generating one decent image is easy. Getting ten images that actually look like a series: same mood, same palette, different topics is the harder part. Firing ten independent prompts at an image model gives you ten unrelated results. So I built a small brand system that every prompt draws from: a shared style anchor, a fixed palette, layout rules, and per-category visual directions. Each prompt is assembled programmatically from those shared pieces rather than written from scratch per title.

## How it works

1. Blog titles are read from a text file
2. Each title gets classified into a visual category via a `gpt-4o-mini` call
3. A structured prompt is assembled from the brand config + that category's visual angle
4. The OpenAI Images API generates one image per title
5. Everything, images, full prompts, category, visual angle is saved to a JSON manifest so every output is traceable
6. A contact sheet is generated for a quick side-by-side review

The Streamlit app wraps the same script and adds per-image regeneration and a custom-prompt refinement flow.

## Files

- `generate_headers.py` - CLI generator
- `app.py` - Streamlit UI
- `brand_config.json` - shared brand constraints every prompt draws from
- `titles_endo.txt` - the 10 blog titles used for this submission
- `output/` - generated images, contact sheet, and manifest

## Running it

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export OPENAI_API_KEY=your_key_here

# generate all titles
python generate_headers.py --titles titles_endo.txt --out output

# mock mode -- no API calls, writes placeholder images
python generate_headers.py --titles titles_endo.txt --out output --mock

# regenerate a single image
python generate_headers.py --single-title "Your Title" --out output

# regenerate with additional instructions
python generate_headers.py --single-title "Your Title" --out output --extra-prompt "warmer tones, more negative space"
```

**Streamlit app:**

```bash
streamlit run app.py
```

Live: [eh-header.streamlit.app](https://eh-header.streamlit.app/)

## Personal Notes

**Consistency is entirely prompt-driven.** There's no technical mechanism forcing the model to match prior outputs. The visual coherence lives or dies on how specific the style anchor is. OpenAI's image API doesn't support persistent seeds or style references across calls.

**Category detection is a chat completion.** Each title goes through a `gpt-4o-mini` call before the image prompt is built. It handles varied phrasing well and falls back to `general` if anything goes wrong, but it does add a call per title.

**The brand palette is inferred.** I derived it from Endo Health's public site reasonable approximation, but not from an official brand guide.

**No retry logic.** A mid-batch API failure stops the run. Worth adding checkpointing if this ever needed to run unattended at scale.

**Negative prompts are plain text.** The API doesn't have a dedicated negative prompt field, so avoidance rules go into the main prompt as natural language which is less reliable than true negative conditioning.

**Fixed output size.** Images are 1536x1024 only. A real CMS would need multiple crops for mobile, social, og:image, etc.
