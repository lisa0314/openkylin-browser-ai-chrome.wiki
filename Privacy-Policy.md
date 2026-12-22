# 小K网页助手 Chrome 版隐私政策

本政策适用于 openKylin 团队发布的小K网页助手 Chrome 扩展 0.1.4。

## 模型请求与网页数据

当你发送消息，或发起网页总结、划词翻译、图片问答、多网页对比等操作时，扩展将完成请求所需的数据直接发送至你选择的 OpenAI 兼容模型接口。这些数据可能包括你的输入、近期对话上下文、所选文字、网页标题和网址、正文、表格、页面结构，以及你发送的图片。

使用浏览器工具时，请求可能涉及当前窗口的标签页标题、网址、标签页标识、所请求的页面控件和工具结果。收藏功能在本机按目标位置检查重复网址，根据你的请求创建或复用收藏夹并添加书签。相关网页、目标收藏夹和操作结果可发送至当前模型，完整书签树留在浏览器中。

图片在发送前仅在本地预览。测试模型连接会向配置的接口发送一条简短的测试消息。如果填写了模型 API Key，它会以 Bearer 凭据发送给配置的接口。模型请求不携带浏览器 Cookie。远程模型接口使用 HTTPS。本机回环地址可使用 HTTP。接收方模型服务商负责按其政策处理和保留已收到的数据。

## 腾讯文档

当你总结腾讯文档或与其对话时，扩展请求腾讯的只读授权，并将授权凭据及必要的文档标识发送至腾讯文档 API，以读取你打开的文档或智能表格。登录和授权页面由腾讯提供。授权回调在 Chrome 内处理。访问凭据仅保存在当前 Chrome 会话内，不会发送给模型。读取的正文根据你的操作发送至所选模型，也可能随请求上下文存储在本地。

## 本地保存与删除

模型配置、API Key、对话记录、偏好和后台请求上下文保存在此扩展的本地存储中，不同步到 Chrome 账号。API Key 未存入加密凭据保险箱。后台按对话保留最近最多 20 轮请求上下文，可能包括已发送的图片、网页资料和工具结果。腾讯授权凭据使用浏览器的会话存储，重启浏览器后需要重新授权。

清除上下文会删除对应的后台上下文。删除对话会同时删除其对话记录和后台上下文。删除模型配置会删除其中的 API Key。卸载扩展可移除扩展存储中的本地数据，已创建的书签由 Chrome 保留。模型服务商或腾讯已收到的数据由各自的服务方管理。

## 用途与权限

扩展将数据用于提供你选择的功能，不出售扩展用户数据，也不用于广告跟踪、无关画像或信用评估。扩展没有配置独立的广告或分析服务。网页脚本用于显示划词工具并在请求时提取网页资料。书签权限在首次使用收藏时按需申请。你可在 Chrome 的扩展程序管理页控制网站访问、禁用或卸载扩展。扩展不在无痕窗口运行。

我们处理扩展用户数据时遵循 [Chrome 应用商店用户数据政策](https://developer.chrome.com/docs/webstore/program-policies/limited-use)，包括其中的有限使用（Limited Use）要求。

## 联系发布者

如有数据处理或隐私问题，请通过 openKylin 的项目反馈页联系发布者。提交反馈时请勿附带 API Key、授权凭据或私人文档。[项目反馈页](https://gitee.com/openkylin/openkylin-browser-ai/issues)

# Xiao K browser assistant for Chrome privacy policy

This policy applies to version 0.1.4 of the Xiao K browser assistant extension for Chrome, published by the openKylin team.

## Model requests and page data

When you send a message or request a summary, selection translation, image Q&A, page comparison, or another model task, the extension sends the data needed for that request directly to your selected OpenAI-compatible model endpoint. This may include your input, recent conversation context, selected text, page titles and URLs, page text, tables, page structure, and images you send.

Browser tools may use tab titles, URLs and identifiers from the current window, the page controls you ask to use, and tool results. The bookmark feature checks for duplicates at the requested destination locally and creates or reuses a folder and adds a bookmark at your request. The relevant page, destination folder, and result may be sent to the current model. The full bookmark tree stays in the browser.

Images are previewed locally until you send them. Testing a model connection sends a short test message to the configured endpoint. If you supply a model API key, it is sent to that endpoint as a Bearer credential. Model requests omit browser cookies. Remote model endpoints use HTTPS. Local loopback endpoints may use HTTP. The receiving model provider processes and retains the data under its own policies.

## Tencent Docs

When you summarize or chat with a Tencent document, the extension requests read-only access from Tencent and sends the authorization credential and required document identifiers to the Tencent Docs API to read the open document or smart sheet. Tencent provides the sign-in and consent page. Chrome handles the authorization callback. The access credential stays in the current Chrome session and is never sent to the model. Retrieved text is sent to your selected model for the requested task and may be stored locally with the request context.

## Local storage and deletion

Model settings, API keys, conversation records, preferences, and request context stay in local extension storage without syncing to a Chrome account. API keys are kept outside an encrypted credential vault. The background keeps up to 20 recent request turns per conversation, which may include images, page data, and tool results already sent. Tencent authorization credentials use browser session storage. Restarting the browser requires reauthorization.

Clearing context removes the corresponding background context. Deleting a conversation removes its record and its background context. Deleting a model configuration removes its API key. Uninstalling the extension removes extension-local data. Chrome retains bookmarks created through the extension. Data already received by a model provider or Tencent is managed by that service.

## Use and permissions

The extension uses data to provide the features you choose. We do not sell extension user data or use it for advertising tracking, unrelated profiling, or credit decisions. The extension has no configured advertising or analytics service. Page scripts display selection tools and extract page data on request. Bookmark access is requested the first time you use bookmarking. You can manage site access, disable the extension, or uninstall it in Chrome. The extension is unavailable in incognito windows.

We handle extension user data in accordance with the [Chrome Web Store User Data Policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use), including its Limited Use requirements.

## Contact

For privacy or data-handling questions, contact the publisher through the openKylin project issue tracker. Keep API keys, authorization credentials, and private documents out of issue reports. [Project issue tracker](https://gitee.com/openkylin/openkylin-browser-ai/issues)
