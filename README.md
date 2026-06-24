# team-claude-skills

团队共用的 Claude Code skills。

## 安装(同事第一次)

克隆本仓库到本地任意位置,然后把需要的 skill 软链接到自己的 Claude Code skills 目录:

```bash
git clone <本仓库地址> ~/team-claude-skills
mkdir -p ~/.claude/skills
ln -s ~/team-claude-skills/prod-ready ~/.claude/skills/prod-ready
```

重启 Claude Code 即可使用。用软链接(`ln -s`)而不是复制,这样以后 `git pull` 更新会自动生效。

## 更新

```bash
cd ~/team-claude-skills && git pull
```

软链接的 skill 会自动跟着更新,无需重新安装。

## 当前 skills

### prod-ready —— 上线就绪度审查

在写代码前审方案、上线前审代码、上线后验环境,产出 🔴/🟡/🟢 分级报告并裁决能否上线。面向中小企业内部 ERP/CRM 和官网。

```
/prod-ready ship     # 上线前审代码
/prod-ready plan     # 写代码前审方案
/prod-ready live     # 上线后连环境验证
```

也可直接说「上线前检查一下」「这个能上线吗」触发。

## 贡献 / 改清单

`prod-ready/checklist.md` 是主清单,按 10 个分类组织,每项标了内部系统(internal)和官网(website)各自的等级。改完 `git push`,同事 `git pull` 即可同步。
