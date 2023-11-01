> Next.js도 module css를 지원하기 때문에, 
> 아래와 같이 세팅 후 client server 재실행하면 module scss 사용 가능하다.


## Install

```bash
# sass 설치
npm install -D sass

# modules className 자동완성 플러그인
npm install -D typescript-plugin-css-modules

```

<br>


## Set files
플러그인 적용을 위해 각 파일에 내용 추가

**tsconfig.json**
```json
{
  "compilerOptions": {
    "plugins": [{ "name": "typescript-plugin-css-modules" }]
  }
}
```

**.vscode/settings.json**

```json
{
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true
}
```