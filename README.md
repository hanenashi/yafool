<p align="center">
  <img src="yafool.jpg" alt="Yafool mascot — a confused Shiba Inu at a retro computer" width="500">
</p>

# Yafool

Yafool is a small helper project for preparing Yahoo! Auctions listings without repeatedly filling everything in by hand.

The basic idea:

1. Pick an item to sell and take its photos.
2. Prepare the title, Japanese description, condition notes, price and shipping details together.
3. Save the listing locally in a clear, reusable format.
4. Let Codex and Playwright fill the Yahoo! Auctions form and verify the result.
5. Review everything yourself and press the final **出品** button.

Yafool should assist with the tedious work, not make unsupervised selling decisions. It must stop on unclear categories, warnings, login challenges or mismatched values, and it must never submit a listing automatically.

The initial design notes, proposed workflow and open questions are in **[battleplan.md](battleplan.md)**.
