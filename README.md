# 临时邮箱 TempMail

打开就有临时邮箱地址，收验证码一键复制。免费开源 Android 工具。

**下载：点右侧 Releases，下载最新版 TempMail APK 即可。**

## 功能

- 打开自动生成临时邮箱，一键复制地址，换一个地址
- 双线路：线路一 Guerrilla Mail、线路二 TempMail.plus，一个连不上自动切备用；网站拒绝某个线路时手动换另一个
- 收件箱每 10 秒自动刷新，新邮件有提示和震动
- 点开看邮件正文，验证码自动识别、高亮大字显示、点一下复制；列表里也会直接显示验证码
- 历史地址保存切换（最多 20 个），可删除
- 深色模式跟随系统，长屏适配

## 提醒

- **只适合一次性验证码，别绑重要账号。** 临时地址随时可能失效，邮件别人也可能看到。
- 线路一地址约 1 小时有效，过期请换新；线路二地址可长期切换回来收信。
- 国内打不开或收不到时，开节点再试。

## 更多工具

作者主页：https://github.com/xiaokeaiagent

## 构建

需要 JDK 17、Android SDK Platform 34 和 Build Tools 34。运行：

```bash
export KEYSTORE_PASSWORD="你的签名密码"
./build.sh
```

首次构建会生成本地 `release.keystore`；请妥善备份，不要把 keystore 上传到公开仓库。后续版本必须使用同一 keystore 签名才能覆盖升级。
<img width="1220" height="2510" alt="temp-mail-screenshot" src="https://github.com/user-attachments/assets/89a523a9-5dca-434b-8292-b226289b61a6" />
