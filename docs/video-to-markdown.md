# 把本地课程视频整理成 Markdown

本次产物是[逐节导读](course-videos.md)。8 章共 74 个 MP4，每个视频看 4 个位置，共 296 帧。这个方法适合查找课程内容。若需要完整讲义，还要转写音轨并回看演示过程。

## 1. 建立清单并抽帧

准备 Python 3 和 OpenCV。在 PowerShell 中运行 `python -m pip install opencv-python`。将下方代码保存为临时目录中的 `sample.py`，运行 `python sample.py "D:\BaiduNetdiskDownload\tensort学习课程"`。每次运行都会创建独立目录，避免覆盖旧笔记。

```python
from pathlib import Path
import sys, tempfile, math
import cv2

root = Path(sys.argv[1]).resolve(strict=True)
files = sorted(p for p in root.rglob("*") if p.is_file() and p.suffix.lower() == ".mp4")
if not files:
    raise ValueError("未找到视频")
dest = Path(tempfile.mkdtemp(prefix="course-"))
print(dest)
rows = ["| 相对路径 | 时长 | 回看点 | 画面编号 | 简介 |", "|---|---|---|---|---|"]
def stamp(t):
    m, s = divmod(round(t), 60)
    return f"{m:02}:{s:02}"

for i, path in enumerate(files, 1):
    cap = cv2.VideoCapture(str(path))
    try:
        fps = cap.get(cv2.CAP_PROP_FPS)
        count = cap.get(cv2.CAP_PROP_FRAME_COUNT)
        if not (fps > 0 and count > 0 and math.isfinite(count + fps)):
            raise ValueError(path)
        duration = count / fps
        for pct in (12, 36, 62, 87):
            cap.set(cv2.CAP_PROP_POS_MSEC, duration * pct * 10)
            ok, frame = cap.read()
            if not ok:
                raise RuntimeError((path, pct))
            image = dest / f"{i:03}-{pct}.jpg"
            image.write_bytes(cv2.imencode(".jpg", frame)[1].tobytes())
        points = "、".join(stamp(duration * x) for x in (.36, .62))
        rows.append(f"| {path.relative_to(root).as_posix()} | {stamp(duration)} | {points} | {i:03} | 待写 |")
    finally:
        cap.release()
assert len(list(dest.glob("*.jpg"))) == 4 * len(files)
(dest / "draft.md").write_text("\n".join(rows) + "\n", encoding="utf-8")
print(len(files), "个视频", len(files)*4, "张图")
```

脚本按路径排序，中文章名的字符顺序可能与教学顺序不同。按章节号和文件名前缀重排整行，保持画面编号不变。帧数除以帧率得到估算时长，遇到可变帧率或末尾定位失败时，用播放器核对实际时长和定位结果。

## 2. 按画面撰写简介

按编号查看四张图。先确认问题，再记录讲师用什么图、代码或结果解释它。比如共享内存上集从矩阵乘法的重复读取引出分块复用，下集转向代码中的加载、同步和累加。给上下集分别写一行，避免按相同课号合并。

若四张图都是相似的代码窗口，放大原图并在切换文件、运行命令或输出结果附近补看。无法确认的参数、性能数字和结论不要猜。表中回看点是抽样位置，只有回放确认过的时间才能标为章节起点。

需要口述细节时，可用本地语音识别工具生成带时间戳的字幕。逐段对照原声和画面校正 API 名称、数字与否定词，再把口述补进对应条目。本次导读未执行这一步。

## 3. 核对后提交

- 以相对路径为键，比较源目录与成稿的文件清单及每项出现次数。分章展示时用章节目录和原文件名还原路径。
- 本课程第 1 至 8 章应分别有 8、15、12、11、10、6、4、8 条。检查重复课号、上下集、截断文件名和没有配套源码的第 8 章。
- 清除所有“待写”，检查回看点落在视频内，预览表格和章节链接。只把成稿放入 docs，保留抽帧和字幕在本地。

```powershell
git status -sb
git add -- docs/course-videos.md
git diff --cached --check
git diff --cached -- docs/course-videos.md
git commit -m "docs: summarize course videos" -- docs/course-videos.md
git push -u origin HEAD
git rev-parse HEAD
git ls-remote origin "refs/heads/$(git branch --show-current)"
```

最后两条命令的提交哈希应相同。
