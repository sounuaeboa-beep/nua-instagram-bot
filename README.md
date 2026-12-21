> **RETIRED on 2026-12-21.** Automatic posting and comment replies are switched off (no schedules). nu.a moved to Meta's own tools. The code is kept so it can be restarted: see the comments at the top of the two workflow files.

# nua-instagram-bot

One automatic Instagram post per day for @nu.a.

```
GitHub Actions (09:45 and 17:45 BRT, best effort: GitHub can start scheduled runs hours late)
  -> catalog.py      real prices/kits/links/photos from the store's public product feed (no credentials)
  -> performance.py  reads likes/comments of our own posts -> data/learnings.md (shown to the caption writer)
  -> formats.py      picks the format: about 40% Reels, 20% carousels (education/multipack days), 40% images
  -> content.py      pillar (40/25/25/10 mix) + product; Claude writes the caption using data/playbook.md and the
                     learnings; a second Claude call reviews it; recent headlines are never repeated
  -> photos.py       picks photos: media/ library, media/lifestyle, and the store's own listing photos;
                     photos used in the last 20 posts are skipped
  -> generate_art.py 4:5 feed post (photo + headline strip) and branded carousel cards
  -> make_reel.py    9.5-13 s vertical Reel: 3-4 photos, zoom/drift motions, cross-fades, "link na bio" end card
  -> publish.py      host on Cloudinary (free), publish image / Reel / carousel via the Instagram API, renew the token
  -> data/history.json  one entry per post (format, photos used); also drives rotation and the no-repeat memory
```

Stories (same workflow, runs right after the feed post; a failure here never affects the post):
```
  -> run_stories.py  one set of 2-3 frames per run, rotating: novo (the new feed post), mito ou verdade, escolha 1 ou 2,
                     dica, kit (kit photo + real price card). 50% of sets promote the feed post.
  -> story_content.py  Claude writes the on-image text, a second call reviews it (facts only, no emojis/URLs)
  -> story_art.py    1080x1920 frames, text kept inside Instagram's safe zone (y 270-1580)
  -> data/stories_history.json  sets, photos and texts used (drives rotation and no-repeat memory)
```
The Instagram API cannot add stickers (poll, question, link), so engagement is asked for in the text (reply 1 or 2)
and the call to action is "link na bio".

Any Reel or carousel problem falls back to a normal image post, so the day's post is never lost.

Comments ("Reply to comments" workflow, every ~20 minutes):
```
  -> engage.py  new comments on the last 12 posts (max 7 days old), each handled once (data/engagement.json)
                - keyword QUERO: private message with the product + kit links and prices from the store feed (no AI),
                  plus a short public "te mandei no direct"
                - anything else: Claude replies (questions, compliments), replies AND flags for a human (complaints,
                  orders, delivery, anything the store facts do not answer), or ignores (spam); a second call reviews
                  every reply and blocks invented facts
                - flagged comments make the run's last step fail on purpose, so GitHub emails you
```
Switches in `data/settings.json`: `auto_reply`, `comment_to_dm`, `dm_keyword`, and `caption_cta_quero` (captions on
comfort/education/kit days end with "Comenta QUERO..."; keep it off until the token has the comments permission).
Needs the Instagram permissions `instagram_business_manage_comments` and `instagram_business_manage_messages`:
re-authorize once with `python scripts/ig_authorize.py` (on your computer) and update the `IG_ACCESS_TOKEN` secret.

## Run it

```bash
pip install -r requirements.txt
python scripts/run_daily.py --dry-run      # caption + image + token check, publishes nothing
python scripts/run_daily.py --dry-run --format carousel   # same, forcing a format: image | reel | carousel (also a choice in the workflow form)
python scripts/run_stories.py --dry-run   # Stories set; --set novo|mito|escolha|dica|kit forces one
python scripts/run_daily.py                # live
```
In GitHub: Actions > "Daily Instagram Post" > Run workflow (dry run is the default for manual runs; the image is
attached to the run as the `dry-run-image` artifact).

## Secrets
See `.env.example`. The scheduled run is live; a failed run makes GitHub email you.

## Changing things
- **Real-model photos (first choice):** `media/real/essencial|invisible|sculpt/`, about 70% of picks on comfort, education
  and aspirational days (35% on kit days). Back views are used only on comfort/aspirational days. To add a new shoot, share
  the Drive files as "anyone with the link", list them in `data/photo_import.json` and push: the "Import real photos"
  workflow downloads, resizes and commits them, then saves a test build (nothing published) to the `test-results` branch.
- **Photos:** product close-ups go in `media/essencial|invisible|sculpt/`; people/lifestyle shots in `media/lifestyle/`
  (used on comfort and aspirational days; wide landscape photos are skipped). Posts are 4:5 (1080x1350): photo on top, text strip below.
- **Voice / strategy:** edit `data/playbook.md` and `scripts/content.py`.
- **Model:** one constant, `MODEL` in `scripts/content.py`.
