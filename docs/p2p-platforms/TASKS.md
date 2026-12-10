# 全国 P2P 平台清退研究 · 任务进度

> 更新日期：2026-12-10
> 当前阶段：第一阶段（全国历史目录归档）
> 总表：[README.md](README.md)
> 原始入口：https://wap.tuandai.com/baike/

## 1. 工作目标与接续方式

建立全国 P2P 历史平台基础名单，并逐家调查清退、刑事立案、失联及兑付进展，作为有利网事件横向对照资料。以后每次继续任务，先读取本文件及最新总表，而不是依赖旧聊天记录。每批完成后更新本文件的当前阶段、实际结果、阻塞项及下一步，提交 GitHub main；不把未执行工作标记完成。

## 2. 三阶段计划

- [ ] 第一阶段：逐页归档团贷网百科导航中24个地区的原始名单；额外保存首页。记录来源URL、采集日期、原始顺序、条目数量及重复项。遇访问失败，保留URL及失败状态，不猜测名单；明确未完成范围。
- [ ] 第二阶段：将已归档目录统一进行跨地区名称去重、集团/别名映射、独立P2P主体识别，再与总表比对。仅目录线索暂归未立案，实际属地待核；同名不同主体不能直接合并；综合品牌、非P2P或身份不明名称留在原始归档中，不强行计入总表。保持四种状态、各一张连续编号表，不新增状态或拆表。
- [ ] 第三阶段：优先回到北京，逐家核实主体、良退、立案、失联与实际兑付，之后按上海、广东、浙江等地区扩展。优先监管、公检法、法院公告、上市公司披露和平台原始公告。当前未完成的北京历史公示和目录候选仍需复核。

## 3. 第一阶段：地区目录采集台账

导航共24个地区；成功完整读取地区专页3个（北京、湖北、陕西），其余21个本轮未能读取。另成功读取百科首页，内容疑以广东为主，不能替代独立广东页。已经归档4个页面，合计697项原始名称（含页内和跨页重复，非唯一平台数量）；本轮新增381项。每个地区必须以实际读到的原始列表为准，失败不等于网页已经下线。

| 地区（原网站标签） | 原页面 | 采集状态 | 原始条目 | 存档 |
| --- | --- | --- | ---: | --- |
| 北京市 | [原页面](https://wap.tuandai.com/baike/index_10_.html) | 已归档 | 316 | [北京](sources/tuandai-beijing-directory.md) |
| 广东省 | [原页面](https://wap.tuandai.com/baike/index_9_.html) | 访问失败，待重试 | — | — |
| 浙江省 | [原页面](https://wap.tuandai.com/baike/index_11_.html) | 访问失败，待重试 | — | — |
| 上海市 | [原页面](https://wap.tuandai.com/baike/index_12_.html) | 访问失败，待重试 | — | — |
| 山东省 | [原页面](https://wap.tuandai.com/baike/index_13_.html) | 访问失败，待重试 | — | — |
| 四川省 | [原页面](https://wap.tuandai.com/baike/index_14_.html) | 访问失败，待重试 | — | — |
| 江苏省 | [原页面](https://wap.tuandai.com/baike/index_15_.html) | 访问失败，待重试 | — | — |
| 湖北省 | [原页面](https://wap.tuandai.com/baike/index_16_.html) | 已归档 | 25 | [第2批](sources/tuandai-directory-batch-02.md) |
| 湖南省 | [原页面](https://wap.tuandai.com/baike/index_17_.html) | 访问失败，待重试 | — | — |
| 河北省 | [原页面](https://wap.tuandai.com/baike/index_20_.html) | 访问失败，待重试 | — | — |
| 甘肃省 | [原页面](https://wap.tuandai.com/baike/index_32_.html) | 访问失败，待重试 | — | — |
| 江西省 | [原页面](https://wap.tuandai.com/baike/index_18_.html) | 访问失败，待重试 | — | — |
| 河南省 | [原页面](https://wap.tuandai.com/baike/index_19_.html) | 访问失败，待重试 | — | — |
| 福建省 | [原页面](https://wap.tuandai.com/baike/index_21_.html) | 访问失败，待重试 | — | — |
| 重庆市 | [原页面](https://wap.tuandai.com/baike/index_22_.html) | 访问失败，待重试 | — | — |
| 安徽省 | [原页面](https://wap.tuandai.com/baike/index_23_.html) | 访问失败，待重试 | — | — |
| 陕西省 | [原页面](https://wap.tuandai.com/baike/index_24_.html) | 已归档 | 4 | [第2批](sources/tuandai-directory-batch-02.md) |
| 辽宁省 | [原页面](https://wap.tuandai.com/baike/index_25_.html) | 访问失败，待重试 | — | — |
| 山西省 | [原页面](https://wap.tuandai.com/baike/index_26_.html) | 访问失败，待重试 | — | — |
| 天津市 | [原页面](https://wap.tuandai.com/baike/index_27_.html) | 访问失败，待重试 | — | — |
| 贵州省 | [原页面](https://wap.tuandai.com/baike/index_28_.html) | 访问失败，待重试 | — | — |
| 广西省 | [原页面](https://wap.tuandai.com/baike/index_29_.html) | 访问失败，待重试 | — | — |
| 云南省 | [原页面](https://wap.tuandai.com/baike/index_30_.html) | 访问失败，待重试 | — | — |
| 黑龙江 | [原页面](https://wap.tuandai.com/baike/index_31_.html) | 访问失败，待重试 | — | — |
| 百科首页（额外） | [原页面](https://wap.tuandai.com/baike/) | 已归档；地区未独立确认 | 352 | [第2批](sources/tuandai-directory-batch-02.md) |

## 4. 目前总表基线

2026-12-10，v0.1.21：422条，已良退22、已立案105、未立案238、已失联57；309项状态资料来源。北京相关250条，另有145条仅据历史目录录入、实际属地待核。北京原始316项、去重314个名称，127个对应既有记录、155个已新增、32个暂不计入。第二阶段应以这份基线做去重；第2批381项暂未加入总表，避免重复增量。

分类互斥：已立案优先；明确结清归已良退；有失联公示且无较晚反向证据归已失联；其余归未立案。未立案仅表示统计口径，不保证没有刑事案件。原始目录独立保留，不将目录本身认定为正式登记名单。

## 5. 当前阻塞及下一步（按顺序执行）

1. 重试未取得的21个地区原链接，优先广东、浙江、上海、山东、四川、江苏；本轮网页检索/打开失败，本地运行环境亦无法解析 wap.tuandai.com DNS。广东、浙江、上海尝试直接打开及变体URL仍失败。
2. 如原链接在用户浏览器能正常打开，使用下方采集脚本导出 JSON，提交到仓库 sources/ 或上传给 ChatGPT；否则尝试公开网页历史存档。若仍不可访问，记录尝试时间和原因，明确缺页后，才决定是否以其他独立来源补充，不把替代来源冒充团贷网原页。
3. 每批保存原始名称及链接、核对平台区块边界与数量、更新采集台账。已有北京归档及第2批不可重复导入。
4. 全部地区归档完成，或明确剩余页面不可恢复后，再进入第二阶段。不得提前把本轮381项按地区或刑事状态定性；第二阶段完成后回北京逐家核查。

## 6. 浏览器辅助采集脚本（备用）

如果用户的浏览器可以访问原站，打开 https://wap.tuandai.com/baike/index_10_.html ，在开发者工具 Console 执行以下脚本。它只读取公开目录页并导出名称和详情链接，不读取登录信息。串行请求，保留每页错误和原始顺序；运行完毕检查每页标题、数量和状态。尚未在真实网页环境运行验证，选择器若与实际HTML不符应调整，不可把空结果当成没有平台。

```javascript
(async () => {
  const links = Array.from(document.querySelectorAll('a[href]'))
    .filter(a => /\/baike\/index_\d+_\.html$/.test(new URL(a.href, location.href).pathname));
  const pages = new Map([[new URL('/baike/', location.origin).href, '百科首页']]);
  for (const a of links) {
    const label = a.textContent.trim();
    if (label && !pages.has(a.href)) pages.set(a.href, label);
  }
  const result = [];
  for (const [url, label] of pages) {
    try {
      const response = await fetch(url, {cache:'no-store'});
      if (!response.ok) throw Error('HTTP '+response.status);
      const doc = new DOMParser().parseFromString(await response.text(), 'text/html');
      const platforms = Array.from(doc.querySelectorAll('a[href]'))
        .filter(a => /\/baike\/platformdetail_\d+\.html$/.test(new URL(a.getAttribute('href'), url).pathname))
        .map((a,i)=>({index:i+1,name:a.textContent.trim(),detailUrl:new URL(a.getAttribute('href'),url).href}))
        .filter(x=>x.name);
      if (!platforms.length) throw Error('未匹配到平台名称，需人工复核');
      result.push({label,url,title:doc.title,ok:true,count:platforms.length,platforms});
    } catch (e) {
      result.push({label,url,ok:false,error:String(e)});
    }
    console.log(label, result.at(-1).ok, result.at(-1).count);
    await new Promise(resolve=>setTimeout(resolve,500));
  }
  const data={collectedAt:new Date().toISOString(),pages:result};
  const href=URL.createObjectURL(new Blob([JSON.stringify(data,null,2)],{type:'application/json'}));
  const a=document.createElement('a');a.href=href;a.download='tuandai-directory.json';a.click();
  setTimeout(()=>URL.revokeObjectURL(href),1000);
  console.table(result.map(({label,ok,count,error})=>({label,ok,count,error})));
})();
```

## 7. 本轮执行记录

- 2026-12-10：确认24个地区导航链接；复核北京原始页面；读取百科首页、湖北及陕西页面，归档381项；21个地区专页未能读取。建立本任务接续文件。总表未导入新目录，仅更新维护入口及记录。
