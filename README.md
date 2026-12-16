# The Corrupto-meter

A satirical single-page mock about corruption in Indian politics. One HTML file, one
folder of images, no build step, no backend.

**Live:** https://utsavtiwary04.github.io/corrupto-meter/

## What it does

- A ten-point dial you drag from left to right. Each stop is one real person, with the
  case, the court, the sentence and what happened on appeal.
- A PIN code box. It reads your postal block off the first two or three digits, the way
  India Post does, and hands you whoever on this list of ten comes from there.
- Three questions about everyday corruption, which match you to your closest neta.

Each section is one full screen and the page snaps between them.

## The rule that decides who is on it

Nine of the ten were convicted in a corruption case by an Indian court, and those
convictions still stand. The tenth, at stop one, had no case filed against him at all,
which is the point of putting him there.

Nobody who was acquitted, discharged, or whose case was quashed, appears here. Several
obvious candidates were dropped for exactly that reason. A score on a corruption meter
asserts something, and it should not assert what the courts did not find.

The ten-point score is an editorial ranking, not a legal measure. It reads roughly as
what the court handed down and how much of it survived appeal. It is not a claim that
one person stole more than another. Where reported figures disagree, as they badly do
for one 1996 raid, the page says so rather than picking a number.

The PIN code lookup matches a postal block to a person on this list of ten. It makes no
claim at all about anyone currently representing you.

## Photographs

Six are reproduced from Wikimedia Commons under their stated free licences, cropped and
with backgrounds removed:

| Person | Credit | Licence |
|---|---|---|
| Lalu Prasad Yadav | Press Information Bureau, Government of India | GODL-India |
| Om Prakash Chautala | Priyash001 | CC0 |
| V. K. Sasikala | Puthiyathalaimurai TV | CC BY 3.0 |
| Madhu Koda | Prime Minister's Office, PIB | GODL-India |
| R. Balakrishna Pillai | Sai K Shanmugam, Shanmugam Studio, Kollam | CC BY-SA 4.0 |
| Manik Sarkar | Press Information Bureau, Government of India | GODL-India |

Four have no freely licensed photograph available, so they are drawn as stencils and
marked as such on their card. A stencil is not a likeness.

## Sources

Every case line comes from reported court proceedings. The links are in the page footer,
along with the India Post PIN zone table the lookup is built from.

## Running it

Open `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
```
