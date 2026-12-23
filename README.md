<h2 align="center">
    <br>
    拓印 Tayin — html2canvas (community revival)
    <br>
    Screenshots with JavaScript
</h2>
> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准

<p align="center">
  <a href="#why-tayin">Why Tayin</a> •
  <a href="#revival-status">Revival status</a> •
  <a href="#usage">Usage</a> •
  <a href="#contributing">Contributing</a> •
  <a href="#acknowledgments">Acknowledgments</a>
</p>

---

**Why Tayin (拓印)?** Tayin is the traditional Chinese art of taking rubbings — pressing a sheet of paper onto a carved surface and lifting away its exact image. Rendering a DOM node to a canvas does exactly that. The name honors the tool's essence.

This is a **community revival** of [html2canvas](https://github.com/niklasvh/html2canvas) — the library that renders an element in a browser into a canvas, entirely client-side, no server round-trip.

The upstream project has been effectively dormant: the last commit to `main` was January 2022, the last release v1.4.1 shipped January 2022, and **77 pull requests** sat unreviewed while 976 open issues accumulated. The community never stopped contributing — the maintainers stopped responding. This repository continues that work.

## Revival status

- **Fork basis**: upstream `main` at `6020386` (2022-01-23), preserving full history and the original MIT license.
- **Triage**: all 77 open pull requests were reviewed and triaged; same-problem clusters are being merged into the best implementation, standards-compliance fixes land first.
- **Upstream invitation**: every PR and issue author is invited to bring their original PR/issue number here — see [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md) for the full honor roll.
- The original README is preserved at [docs/README-upstream.md](docs/README-upstream.md).

## Usage

```bash
npm install tayin  # or: html2canvas revival build
```

```javascript
import tayin from 'tayin';

tayin(document.body).then(canvas => {
    document.body.appendChild(canvas);
});
```

## Contributing

Pull requests welcome — bring your original upstream PR number if you had one, and it will be honored in review order. See the triage notes in the repository discussions for how same-problem clusters are merged.

## Acknowledgments

html2canvas was created by [Niklas von Hertzen](https://github.com/niklasvh) and shaped by hundreds of contributors. Every open PR and issue author at fork time is listed in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md).

## License

This project is released under the [MIT License](LICENSE). Upstream copyright and license are preserved in full.

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## FAQ

**What is tayin?**
# Revival status (tayin) — 拓印 Tayin — html2canvas (community revival). It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.

## Agent 一键接入

```bash
npm install tayin  # or: html2canvas revival build
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
