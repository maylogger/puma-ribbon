# puma-ribbon

終端機裡的飄帶動畫。用 [tui](https://github.com/vercel-labs/tui) 畫的，可用 Node 直接跑，或編成原生執行檔。

## 執行

```bash
pnpm install
node puma-ribbon.ts
```

編譯成原生執行檔：

```bash
pnpm build
./puma-ribbon
```

## 操作

| 操作      | 作用         |
| --------- | ------------ |
| 拖曳      | 平移畫面     |
| 滾輪上下  | 縮放         |
| 滾輪左右  | 水平平移     |
| `↑` / `↓` | 調整風力     |
| `r`       | 回復預設視角 |
| `q`       | 離開         |
