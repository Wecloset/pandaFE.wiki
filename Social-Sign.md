Social Sign
======================

> 1. Google, Kakao 를 이용한 회원가입
> 2. Next Auth 를 이용한 회원처리


## 1. 작업 구현 계획
1. Google 과 KaKao 를 이용해서 로그인을 한다.
2. session 이 저장된다.
3. session 을 가지고 prisma 에 email 을 저장한다.
4. email 이 존재하지않으면 signtag 로 이동해서 tag 를 저장하고, 태그, 프로필사진, 닉네임을 prisma 에 저장한다.
5. 회원가입을 완료하면 login 으로 화면을 이동시킨다. 
6. 화면을 이동시키는 동시에 session 을 제거해서 로그아웃시킨다.


### 1-1 Google 과 KaKao 를 이용해서 로그인을 한다.
```typescript
// Google Auth 와 KaKao Auth 를 이용하면 로그인만 가능, 회원가입 불가능 그래서 아래처럼 구현
const { data: session } = useSession(); // useSession 을 이용해서 유저 정보를 저장

useEffect(() => {
    if (session && data && data.user.keywords) {
      //키워드가 존재하지 않으면 유저정보가 없으므로 회원가입
      if (data.user.keywords.length === 0 && !alerted.current) {
        alerted.current = true;
        router.replace(
          {
            //로그인 후 signtag 로 이동
            pathname: "/sign/signtag",
            query: {
              email: session.user?.email,
            },
          },
          "/sign/signtag",
        );
        return;
      } else {
        // 키워드가 존재하면 존재하는 회원이기때문에 여기서 구문처리
        setToast("유저 정보가 이미 존재하여 로그인처리 됩니다.");
        setTimeout(() => router.replace("/"), 2500);
        return;
      }
    }
  }, [data]);
```	

### 1-2 SignTag 에서 해당 태그를 최소 1개이상 저장한다
### 1-3 회원가입 마지막 페이지에서는 User 의 이미지와 닉네임을 중복체크를 통해서 이루어진다.
### 1.4 회원가입이 완료되면 세션을 지운다.
- 이부분이 가장 중요하다. Auth 는 로그인을 위한 로직이기에 회원가입을 email 을 이용해서 했기에, 마지막에 로그아웃을 해줘야한다.
```typescript
const { mutate: profileMutate, isLoading: profileLoading } = useMutation(
    createProfile,
    {
    //회원가입을 할 경우에 로그인 되어있어서 강제 로그아웃시킴
      onSuccess: () => {
        router.replace("/sign/welcome");
        signOut({ redirect: false }); 
      },
      onError: ({ response }) => {
        alert(response.data.message);
      },
    },
  );
```
