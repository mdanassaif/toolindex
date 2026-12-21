# ToolIndex

**List once, linked forever.**

A tiny hand-reviewed directory of good tools. Makers add themselves with a pull request — every listing gets a permanent **dofollow backlink**. No fees, no forms, no nofollow.

**[→ Live site](https://YOUR_USERNAME.github.io/toolindex/)**

> Links in this README are nofollow (GitHub adds that automatically). The **dofollow links live on the site** — that's the product.

---

## The Index

| Tool | What it does |
|------|--------------|
| <img src="https://warmup.rocks/favicon.ico" width="16" height="16"> [**Warmup Rocks**](https://warmup.rocks/) | Your cache is cold. Your visitors pay for it. |
| [**Small Biz Pricing Tools**](https://dotorymook-studio.github.io/small-biz-pricing-tools/) | 38 free pricing, profit and tax calculators for small service businesses. |

---

## Add your tool

One way in: **a pull request.**

1. Fork this repo and open `index.html`
2. Find the `TOOLS` array (top of the `<script>` block, clearly marked) and add:

```js
{
  name: "Your Tool",
  url: "your-tool.com",
  tagline: "One honest sentence. What it does, for whom.",
  icon: "https://your-tool.com/favicon.ico"
}
```

3. Add a matching row to the table above
4. Open the PR — merged in ~24h if it checks out

**Rules:** live, working product · you own or represent it · tagline ≤ 80 chars · no adult, gambling, malware, or link farms.

---

## Owner setup

1. Create a repo named `toolindex`, upload these files
2. Find-and-replace `YOUR_USERNAME` with your GitHub username
3. **Settings → Pages → Deploy from branch → `main` / root → Save**
4. Live at `https://YOUR_USERNAME.github.io/toolindex/`

## License

[MIT](LICENSE)
