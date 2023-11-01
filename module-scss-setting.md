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

<br>
<br>

## Error

혹시 안된다면, 

- [ ] client 서버 재실행 했는지 (`ctrl+C` 후 `npm run dev`)
- [ ] sass가 global로도 깔려있는지 

재확인하자. <br>
과거에 sass를 global로 설치해서 이게 필수인진 잘 모르겠지만...... <br>
예전에 react로 협업 할 때, 그냥 install한 경우에 실행이 안된 적이 있어서 <br>
혹시나 위 과정을 다 실행했는데 안된다면 확인해 볼 필요는 있는 것 같다. 