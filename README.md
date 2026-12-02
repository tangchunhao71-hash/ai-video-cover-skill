# AI 视频封面 Skill

从视频中找出最值得点开的实际结果，再把工具、短标题和实操画面排成清楚的封面。支持 B 站首页推荐 4:3、个人空间 16:9，以及小红书笔记 3:4 竖版。

## 使用

```bash
npx skills add tangchunhao71-hash/ai-video-cover-skill --skill ai-video-cover
```

在支持 Agent Skills 的工具里调用 `$ai-video-cover`，附上视频、字幕或演示截图。可以这样调用。

> 给这期 AI 教程做两张 B 站封面。从实际演示挑一个结果，把涉及的工具放到对应步骤，再分别排 4:3 和 16:9。

[Skill 入口](skills/ai-video-cover/SKILL.md) · [B 站排版规则](skills/ai-video-cover/references/bilibili.md) · [B 站 HTML 起稿](skills/ai-video-cover/assets/bilibili-cover.html)

小红书用上方标题、下方大窗口和可选的右下角人物。查看 [小红书排版规则](skills/ai-video-cover/references/xiaohongshu.md) 和 [3:4 HTML 起稿](skills/ai-video-cover/assets/xiaohongshu-cover.html)。

其他平台可以使用同一套选题和取证原则，另补各自的尺寸、裁切、界面叠层和缩略图验收规则。

窗口构图参考了 oil 欧呦的公开视频封面在 [B 站](https://space.bilibili.com/13030183) 和 [小红书](https://www.xiaohongshu.com/user/profile/5f4dfecb000000000100571d) 上的不同排法。本仓库的文字和起稿文件采用 [MIT 许可](LICENSE)。
