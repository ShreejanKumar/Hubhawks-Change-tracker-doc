---
paths:
  - 'style_guides/**'
  - 'style_guides.py'
  - 'scripts/extract_style_guides.py'
  - 'gemini_client.py'
---

# Style guides and the variant split

History: `C:/Users/kumar/Downloads/README.md` (local, not in the repo) §4.3, §4.4, §4.7, §6.

## Who decides what

- The **user-selected variant alone** (British/American) decides: spelling variant (-ise/-ize,
  -our/-or…, per cent/percent), punctuation placement against the closing quote, the serial comma
  (BrE omitted unless needed for clarity, AmE always; client's rules doc, Nov 2026), and preterite
  forms (BrE dreamt/learnt/burnt vs AmE -ed). Variant conventions never touch quotations, titles of
  published works (references keep their printed spelling) or people's names. These rules live **only in the system prompt**.
- The **quote-mark style** (single/double) is set in code for the whole manuscript (user's decision,
  Oct 2026): `main._quote_style` counts the opening quote marks of each kind in the original text, the
  majority wins (tie → variant default: British single, American double), and `_convert_quotes`
  converts every quotation to it after Gemini (a quote within a quote gets the other style). The
  prompt tells Gemini never to convert between single and double.
- The **style guide** decides everything else: numbers, dates, citations, capitalisation of terms,
  abbreviations, italics, hyphenation and usage.
- So the style guide `.txt` files must never state a spelling variant or a quote-mark rule. If a
  client asks for one, it goes in the prompt and depends on the variant.

## The .txt files

- `style_guides/*.txt` are the source of truth. They were extracted from the PDFs once and then
  edited by hand (noise removed, variant declarations stripped, precedence notes added).
  **Never regenerate them from the PDFs.** That would undo the edits.
- They are sent with every call, so their length is a cost on every request. Keep edits concise.
- To add a guide, add the `.txt` and register it in `config.STYLE_GUIDES` (`label`, `path`).
  `style_guides.load_style_guides` caches them.

## Spelling

Never add a dictionary-based BrE/AmE pass (it produced filter→philtre, draft→draught). Word choice
needs sentence context, so it stays with the model.
