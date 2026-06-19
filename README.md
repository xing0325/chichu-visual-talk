# Chichu Visual Talk

一个替代 PPT 的静态分享网站，适合 GitHub Pages 部署。

本地预览：

```bash
python -m http.server 4173
```

部署方式：

```bash
git init
git add .
git commit -m "Launch visual talk site"
gh repo create chichu-visual-talk --public --source . --push
gh api -X POST repos/xing0325/chichu-visual-talk/pages -f source.branch=main -f source.path=/
```
