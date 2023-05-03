User Login
======================

## 
1. Google 과 KaKao 를 이용해서 로그인을 한다. => 일치하는 이메일이 존재하면 로그인 성공
2. Panda 회원가입 User => 일치하는 이메일과 비밀번호가 일치하면 로그인 성공
3. session 을 쿠키에 저장
4. 로그인 완료되면 main 으로 페이지 이동
5. 에외처리
- 유저가 존재하지 않으면 회원가입하도록 회원가입 페이지로 이동
- 각 유저의 로그인은 3시간 기준으로 만료시간 설정


### 1-1  회원정보 확인
```typescript
  useEffect(() => {
    // session 과 data 가 존재하지 않으면 유저 정보 존재 x => 회원가입으로 유도
    if (session && data) {
      if (data.user.keywords.length === 0 && !alerted.current) {
        alerted.current = true;
        setModalState({
          message: "유저 정보가 존재하지 않습니다.,회원가입을 진행할까요?",
          btnText: "회원가입 하기",
          submit: goSignPage,
        });
        return;
      } else {
        // 유저정보가 존재하므로 main 으로 이동
        router.push("/");
        return;
      }
    }
  }, [data]);
```	

### 1-2 회원정보 확인 후 유저가 존재하지 않을때
```typescript
    // 회원정보 없어서 위 useEffect 내부의 goSignPage 함수 작동
  const goSignPage = (session: { user: { email: string } }) => {
    router.push(
      {
        pathname: "/signtag",
        query: {
          email: session.user?.email,
        },
      },
      "/signtag",
    );
  };
```

### 1-3 소셜로그인을 클릭하는 코드 
```typescript
    //Next-Auth 의 singIn 을 사용해 google, kakao 의 아이디가 존재하는 경우 로그인처리
  const GoogleLogin = async () => {
    await signIn("google");
  };
  const KakaoLogin = async () => {
    await signIn("kakao");
  };
```
### 1.4 Panda 자체의 로그인 처리할때
```typescript
const onSubmit = async (data: LoginProps) => {
    //session 을 쿠키에 저장하기 위해서 Next-Auth 의 signIn 사용
    const result = await signIn("credentials", {
      redirect: false,
      email: data.email,
      // 비밀번호는 hash 를 한후 compare
      password: createHashedPassword(data.password),
      nickname: data.nickname,
    });

    !result?.error ? router.replace("/") : setToast(result.error, true);
  };
```

### 1.5 Next-auth 를 이용한 로그인 처리
```typescript
NextAuth({
  session: {
    strategy: "jwt", // 기본설정도 true지만 명시적으로 설정함. (로그인 성공시 쿠키에 jwt토큰 생성 확인)
    maxAge: 3 * 60 * 60, // 로그인 만료시간 3 시간 설정
  },
  providers: [
    CredentialsProvider({
      name: "Credentials",
      async authorize(credentials: Credentials) {
        // 로그인할때 credential 에 email, password,nickname 을 인자로 제공
        const { email, password, nickname } = credentials;
        const CheckUser = await client.user.findMany({
          where: {
            email,
            password,
          },
        });
        if (CheckUser.length === 0) {
          throw new Error("유저 정보를 찾을 수 없습니다.");
        } else {
          return { email, nickname };
        }
      },
    }),
    // 소셜 로그인은 Next-auth의 Provider 사용
    GoogleProvider({
      clientId: process.env.GOOGLE_ID as string,
      clientSecret: process.env.GOOGLE_SECRET as string,
    }),
    KakaoProvider({
      clientId: process.env.KAKAO_CLIENT_ID as string,
      clientSecret: process.env.KAKAO_CLIENT_SECRET as string,
    }),
  ],
  callbacks: {
    //signIn 함수의 인자 account 를 이용해서 소셜 회원가입인지 자체 회원가입인지 확인
    async signIn({ user, account }) {
      const email = user.email;
      const myString: string = email?.toString() || "";
      if (account?.type === "credentials") return true;
      if (account?.provider === "google") {
        const existGoogle = await client.user.findMany({
          where: {
            email: myString,
          },
        });
        // 소셜 계정이 존재하지 않으면 회원가입
        if (existGoogle.length === 0) {
          await client.user.create({
            data: {
              email: myString,
              password: createHashedPassword(user.id),
            },
          });
        }
      } else {
        const existKakao = await client.user.findMany({
          where: {
            email: myString,
          },
        });
        if (existKakao.length === 0) {
          await client.user.create({
            data: {
              email: myString,
              password: createHashedPassword(user.id),
            },
          });
        }
      }
      return true;
    },
  },
});
```
### 1.6 로그인 처리가 완료되면 session 을 쿠키에 만료시간 3시간 설정후 메인으로 이동
### 1.7 로그아웃은 mypage/profile 에서 가능
```typescript
// Next-Auth 의 signOut 을 사용해서 cookie 에 저장된 session 을 지우고 Login 으로 이동
  const signout = () => {
    router.replace("/login").then(() => signOut());
  };

```

### 1.8 관련 자료
* Google-Auth : https://developers.google.com/identity/protocols/oauth2?hl=ko
* Next-Auth : https://next-auth.js.org/getting-started/introduction
* KaKao-Auth : https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api
* cookie,session,jwt : https://tecoble.techcourse.co.kr/post/2021-05-22-cookie-session-jwt/