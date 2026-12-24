<picture>
  <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./rail/midnight.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="./rail/sunset.png">
  <source media="(prefers-color-scheme: dark)" srcset="./rail/midnight.gif">
  <img src="./rail/sunset.gif" width="100%" alt="Anish Raj, open-source developer in India. A passenger train crosses a river beneath the city skyline.">
</picture>

I’m **Anish Raj**. I build open-source tools for people who work with data. I’m especially interested in bugs that leave the numbers looking right.

A pandas merge can keep every row and the same sales total while moving an ₹8,000 order to the wrong customer. I built [**Arnio**](https://github.com/im-anishraj/arnio) to show which orders would change hands before you run the merge. [Try the challenge →](https://arnio.site/challenge.html)

## Open-source contributions

| Project | What I worked on | Pull request |
| --- | --- | --- |
| MCSManager | Fixed a path traversal bug in the file manager. | [#1949 · Merged](https://github.com/MCSManager/MCSManager/pull/1949) |
| prompts.chat | Directed new prompts to the submission form and documented the project’s spam policy. | [#954 · Merged](https://github.com/f/prompts.chat/pull/954) |
| NVIDIA CCCL | Added a C++ test for how parallel `std::minmax_element` handles ties and empty ranges. | [#13379 · Open](https://github.com/NVIDIA/cccl/pull/13379) |

## Projects I maintain

- [**Arnio**](https://github.com/im-anishraj/arnio) · Preview pandas joins and check incoming CSVs against a trusted baseline. [Read the Guard example](https://github.com/im-anishraj/arnio/releases/tag/v2.6.0)
- [**PLUOS**](https://github.com/im-anishraj/pluos) · Write a typed program that validates JSON and compiles to a standalone executable. [Run it in your browser](https://im-anishraj.github.io/pluos/)
- [**CampaignCue**](https://github.com/im-anishraj/instagram-comment-to-dm) · Send a private reply when someone asks for a link in an Instagram comment.
- [**Dooma**](https://github.com/im-anishraj/dooma) · Practice timed coding interviews in your terminal, even offline.

<details>
<summary><strong>Who gets seat 17?</strong> A one-minute puzzle about joins</summary>

<img src="./rail/ticket-anish.png" width="100%" alt="Arnio Express reservation 0101 for Anish, passenger ID AC7, seat 17.">

The passenger list contains Anish (`AC7`) and Ravi (`ac7`). The booking system lowercases only the ID on the ticket before it looks up the passenger. Exactly one record matches.

**Ravi gets the seat.** The lookup uses `ac7`. The many-to-one check passes, but the ticket has changed hands. [See how Arnio spots the swap](https://arnio.site/challenge.html).

</details>

<details>
<summary><strong>Next stop, GitHub!</strong> An announcement in Bhojpuri</summary>

```bhoj
bola "Agila station, GitHub!"
```

In [Bhojpuri-Lang](https://github.com/im-anishraj/bhojpuri-lang), `bola` means “say.” [Try changing the destination](https://bhojpuri-lang.vercel.app/).

</details>

---

[LinkedIn](https://www.linkedin.com/in/im-anishraj/) · [All repositories](https://github.com/im-anishraj?tab=repositories) · [Contribute to Arnio](https://github.com/im-anishraj/arnio/blob/main/CONTRIBUTING.md)
