# FE Project 구성

# 1\. 프로젝트 구성 시 고려해야 할 사항

*   **Tech Stack**을 정합니다.
    
    *   각 기술은 논문 검색 서비스와 궁합이 맞을까요?
        
    *   각 기술은 (다른 기술에 비해) 어떤 부분에서 이점이 있을까요?
        
    *   담당자가 충분히 감당 가능할 러닝 커브를 가지고 있나요?
        
*   **Project Structure**를 구성합니다.
    
    *   각 Folder는 존재 의의를 명확하게 가지고 있나요?
        
    *   Next.JS의 App Router 구조와 궁합이 잘 맞나요?
        
    *   SOLID 법칙을 준수하는 설계인가요?
        
*   **Code Convention**을 정합니다.
    
*   FE를 쉽게 Local에서 돌릴 수 있도록 **README를 작성**합니다.

*   Dev, Prod Environment를 설정합니다.
    

# 2\. 예상 Project 구성

## 2-1. Tech Stacks

### Package Manager

*   **Yarn v1** (Classic)

### Yarn Classic을 선택한 이유

### 요약

*   NPM보다 Yarn이 더 빠르다.
    
*   Yarn도 v1 (Classic)과 v2 이후 (Berry)로 나뉜다.
    
*   v2는 PnP, Zero-Install 등의 편리 기능을 제공하지만, 호환성이 떨어진다.
    
*   실제로 Project를 구성해 본 결과, 중요 라이브러리에서 호환성 이슈가 생겨 v1을 사용하기로 했다.
    

### Yarn Berry

*   **PnP (Plug & Play)**
    
    *   Folder Structure로 의존성을 명시하지 않고, 의존성 트리가 담긴 파일 하나로 의존성을 명확히 한다.
        
        *   기존 PM이 가지는 허점 중 하나인 유령 의존성 (Ghost Dependency)을 해결할 수 있다.
            
    *   node\_modules를 생성하지 않고, 모든 의존성을 한 폴더에 zip 형태로 관리한다.
        
        *   특정 의존성이 중복 설치되는 것을 막을 수 있으며, 압축되어 관리되므로 리소스를 절감할 수 있다.
            
*   **Zero-Install**
    
    *   리소스 경량화로 인해 모든 의존성을 Git으로 관리하는 것이 “현실적으로” 가능해졌다.
        
    *   즉, git clone이나 pull한 후에 의존성 업데이트를 할 필요가 없어지므로 매우 간편한 세팅이 가능해진다.
        
*   **단점**
    
    *   전통적인 node\_modules 구조가 아니므로, 일부 라이브러리에서 PnP를 지원하지 않을 수 있다.
        
    *   Zero-Install의 경우, Git의 Daily Limit에 걸릴 가능성이 있음을 염두해야 한다.

### 참고

*   [https://toss.tech/article/lightning-talks-package-manager](https://toss.tech/article/lightning-talks-package-manager)
    
*   [https://toss.tech/article/node-modules-and-yarn-berry](https://toss.tech/article/node-modules-and-yarn-berry)
    

### Base

*   **Next.JS v14**

*   **React v18**
    
*   **Typescript v5**

### Next.JS를 선택한 이유

*   **컴포넌트 단위로 다양한 렌더링 전략을 구사할 수 있다.**
    
*   **자체적으로 라우팅 기능을 제공한다.**
    
*   **이미지 및 폰트 최적화 기능을 제공한다.**    

### Design

*   **TailwindCSS**
    
*   **Next UI**

### State Management

*   **Jotai (Client State)**

### Jotai를 선택한 이유

### 후보

*   Zustand - [https://zustand-demo.pmnd.rs/](https://zustand-demo.pmnd.rs/)
    
*   Jotai - [https://jotai.org/](https://jotai.org/)

### 요약

*   **React Suspense를 지원한다.**
    
    *   컴포넌트의 비동기 처리를 React 내부 프레임워크와 쉽게 연동할 수 있다.
        
*   **Bundle Size가 가장 작다.**
    
    *   Bundle이란?
        
        *   Front-End에서 사용자에게 전달되는 최종 결과물이다.
            
        *   다양한 라이브러리의 코드가 포함되는데, 크기가 작을수록 더 빠르게 전달된다.
            
    *   Minified / Gzipped
        
        *   Zustand : 12KB / 4.3KB
            
        *   Jotai : 6.8KB / 2.9KB
            
### 참고

*   [https://kir93.tistory.com/entry/React-차세대-상태관리-라이브러리-Zustandredux-toolkit-vs-JotaiRecoil](https://kir93.tistory.com/entry/React-%EC%B0%A8%EC%84%B8%EB%8C%80-%EC%83%81%ED%83%9C%EA%B4%80%EB%A6%AC-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-Zustandredux-toolkit-vs-JotaiRecoil)
    
*   [https://programming119.tistory.com/263](https://programming119.tistory.com/263)
    
*   [https://www.reddit.com/r/reactnative/comments/10vvt1g/jotai\_or\_zustand\_for\_my\_senior\_project/](https://www.reddit.com/r/reactnative/comments/10vvt1g/jotai_or_zustand_for_my_senior_project/)
    

*   **Tanstack Query (Server State)**

### Tanstack Query (이전: React Query) 가 무엇인가요?

*   [https://tanstack.com/query/latest](https://tanstack.com/query/latest)
    
*   [https://tech.osci.kr/react-query/](https://tech.osci.kr/react-query/)
    
*   [https://tech.kakaopay.com/post/react-query-1/](https://tech.kakaopay.com/post/react-query-1/)
    
*   [https://highjoon-dev.vercel.app/blogs/1-practical-react-query](https://highjoon-dev.vercel.app/blogs/1-practical-react-query)

## 2-2. Project Structure

*   **app**
    
    *   Next.JS App Router의 시작 지점으로, app 내의 폴더 구조가 라우팅 구조가 된다.
        
*   **public**
    
    *   이 페이지가 정적으로 제공하는 리소스를 담고 있다.
        
*   **test**
    
    *   Unit Test, E2E Test 코드 등을 담고 있다.
        
*   **config**
    
    *   이 프로젝트의 다양한 환경설정을 담고 있다.
        
*   **features**
    
    *   이 서비스의 특정 기능을 담고 있다.
        
    *   **some-feature**
        
        *   **components, hooks, actions, stores, utils, types**
            
*   **components**
    
    *   공용 컴포넌트를 담고 있다.
        
    *   Design System에서 정의된 (공용) 컴포넌트가 여기에 위치된다.
        
*   **hooks**
    
    *   공용 Hook을 담고 있다.
        
*   **actions**
    
    *   공용 서버 요청 기능을 담고 있다.
        
*   **stores**
    
    *   공용 (Client State의) Store를 담고 있다.
        
*   **utils**
    
    *   공용 유틸리티 기능을 담고 있다.
        
*   **types**
    
    *   공용 타입 정의를 담고 있다.
        

### 참고

*   [https://github.com/alan2207/bulletproof-react](https://github.com/alan2207/bulletproof-react)
    
*   [https://nextjs.org/docs/getting-started/project-structure](https://nextjs.org/docs/getting-started/project-structure)
    
*   [https://medium.com/@mertenercan/nextjs-13-folder-structure-c3453d780366](https://medium.com/@mertenercan/nextjs-13-folder-structure-c3453d780366)
    

## 2-3. Code Convention

*   Code Formatting
    
    *   **Prettier**
        
        *   ```
            {
              // 한 줄의 최대 길이를 80글자로 지정합니다.
              "printWidth": 80,
              
              // 세미콜론을 강제합니다.
              // 참고 : JS 문법은 세미콜론이 선택입니다.
              "semi": true,
              
              // 작은 따옴표를 사용하지 않고 큰 따옴표로 통일합니다.
              // 참고 : JS 문법은 문법상 따옴표의 구분이 없습니다.
              "singleQuote": false,
              
              // Tab이 차지하는 공백을 2칸으로 지정합니다.
              "tabWidth": 2,
              
              // 쉼표를 마지막 Property에도 표기합니다. 모든 Scheme에 적용합니다.
              "trailingComma": "all",
            }
            ```
            
*   Code Linting
    
    *   **ESLint (Default)**
        
    *   **Airbnb**
        
        *   Airbnb에서 창시한 JS Style Guide입니다.
            
        *   [https://github.com/airbnb/javascript](https://github.com/airbnb/javascript)
            
    *   **(Next) Core Web Vitals**
        
        *   Next.JS에서 기본적으로 제공하는 Style Guide입니다.
            
        *   웹 개발자를 대상으로 [https://web.dev/explore/learn-core-web-vitals?hl=ko](https://web.dev/explore/learn-core-web-vitals?hl=ko) 를 지킬 수 있도록 합니다.