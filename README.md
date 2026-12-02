# AI 视频封面 Skill

从视频中找出最值得点开的实际结果，再把工具、短标题和实操画面排成清楚的封面。首版支持 B 站首页推荐 4:3 和个人空间 16:9。

## 使用

```bash
npx skills add tangchunhao71-hash/ai-video-cover-skill --skill ai-video-cover
```

在支持 Agent Skills 的工具里调用 `$ai-video-cover`，附上视频、字幕或演示截图。可以这样调用。

> 给这期 AI 教程做两张 B 站封面。从实际演示挑一个结果，把涉及的工具放到对应步骤，再分别排 4:3 和 16:9。

[Skill 入口](skills/ai-video-cover/SKILL.md) · [B 站排版规则](skills/ai-video-cover/references/bilibili.md) · [本地 HTML 起稿](skills/ai-video-cover/assets/bilibili-cover.html)

其他平台可以使用同一套选题和取证原则，另补各自的尺寸、裁切、界面叠层和缩略图验收规则。

B 站窗口式构图参考了 [oil 欧呦的公开视频封面](https://space.bilibili.com/13030183)。本仓库的文字和起稿文件采用 [MIT 许可](LICENSE)。
