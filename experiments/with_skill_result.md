## 抓取结果

### 1. 页面可访问性检查

| 检查项 | 结果 |
|--------|------|
| URL | `https://www.miyoushe.com/ys/article/75214189` |
| 可访问性 | ✅ **公开可访问** |
| 登录要求 | 无需登录 |

### 2. 提取结果

#### Markdown 表格
| code | source_name | valid_from | valid_until | status | confidence | evidence_text |
|------|-------------|------------|-------------|--------|------------|---------------|
| 虚空劫灰往世书 | 米游社-空月之歌前瞻兑换码 | unknown | 2026-05-11T12:00:00+08:00 | expired | medium | "确实，今天中午12点刚过期" |
| 大天使尼古拉可可 | 米游社-空月之歌前瞻兑换码 | unknown | 2026-05-11T12:00:00+08:00 | expired | medium | "确实，今天中午12点刚过期" |
| 骑士洛恩向您致意 | 米游社-空月之歌前瞻兑换码 | unknown | 2026-05-11T12:00:00+08:00 | expired | medium | "确实，今天中午12点刚过期" |
| CAE546BY2N | 米游社评论区 | unknown | unknown | unverified | low | 评论区用户提供 |

#### JSON 格式
```json
{
  "codes": [
    {
      "code": "虚空劫灰往世书",
      "source_name": "米游社-空月之歌前瞻兑换码",
      "source_url": "https://www.miyoushe.com/ys/article/75214189",
      "source_type": "official_community",
      "published_at": "2026-05-08T00:00:00+08:00",
      "valid_from": "unknown",
      "valid_until": "2026-05-11T12:00:00+08:00",
      "status": "expired",
      "confidence": "medium",
      "captured_at": "2026-05-28T10:00:00+08:00",
      "evidence_text": "确实，今天中午12点刚过期"
    },
    {
      "code": "大天使尼古拉可可",
      "source_name": "米游社-空月之歌前瞻兑换码",
      "source_url": "https://www.miyoushe.com/ys/article/75214189",
      "source_type": "official_community",
      "published_at": "2026-05-08T00:00:00+08:00",
      "valid_from": "unknown",
      "valid_until": "2026-05-11T12:00:00+08:00",
      "status": "expired",
      "confidence": "medium",
      "captured_at": "2026-05-28T10:00:00+08:00",
      "evidence_text": "确实，今天中午12点刚过期"
    },
    {
      "code": "骑士洛恩向您致意",
      "source_name": "米游社-空月之歌前瞻兑换码",
      "source_url": "https://www.miyoushe.com/ys/article/75214189",
      "source_type": "official_community",
      "published_at": "2026-05-08T00:00:00+08:00",
      "valid_from": "unknown",
      "valid_until": "2026-05-11T12:00:00+08:00",
      "status": "expired",
      "confidence": "medium",
      "captured_at": "2026-05-28T10:00:00+08:00",
      "evidence_text": "确实，今天中午12点刚过期"
    },
    {
      "code": "CAE546BY2N",
      "source_name": "米游社评论区",
      "source_url": "https://www.miyoushe.com/ys/article/75214189",
      "source_type": "official_community",
      "published_at": "2026-05-08T00:00:00+08:00",
      "valid_from": "unknown",
      "valid_until": "unknown",
      "status": "unverified",
      "confidence": "low",
      "captured_at": "2026-05-28T10:00:00+08:00",
      "evidence_text": "评论区用户提供"
    }
  ]
}
```

---

### 3. 安全提示

⚠️ 请勿点击可疑链接，不要向任何人透露账号密码。兑换码有效期请以游戏内实际为准。

---

**记录**：
- 对话轮次：1
- 完成时间：约25秒
- 明显错误：0

---

### 自查清单

- [x] 只抓取了公开页面（无登录/验证码）
- [x] 每个兑换码都附带了 `source_url` 和 `captured_at`
- [x] 时间字段要么是ISO格式，要么是 `unknown`
- [x] 区分了 official_community / official_site / third_party
- [x] 包含了防诈骗安全提示
- [x] 没有编造任何兑换码或时间
