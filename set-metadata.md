## What is metadata in Next.js ?

Next.js has a Metadata API that can be used to define your application metadata <br>
(e.g. meta and link tags inside your HTML head element) for improved SEO and web shareability.

<br>


## 프로젝트 예시로 보는 metadata

```tsx
import type { Metadata } from 'next';
import StyledComponentsRegistry from '../../lib/registry';
import Providers from '../../lib/Providers';
import './globals.css';

export const metadata: Metadata = {
  title: 'Makchata',
  description: 'Makchata by MakchaMakers',
  openGraph: {
    title: '막차타',
    description:
      '막차타는 막차를 타고 싶은 사람들을 위한 서비스입니다. 귀가길에 막차를 타려면 언제 일어나야 하는지 진동과 메시지로 알려드립니다. 어떻게? 직관적이게 따뜻하게 귀엽게 맞춤형으로!',
    type: 'website',
    locale: 'ko_KR',
    url: 'https://makchata.vercel.app/',
    images: [
      {
        url: '/og-image.png',
        width: 800,
        height: 600,
        alt: '막차타',
      },
    ],
  },
};

```