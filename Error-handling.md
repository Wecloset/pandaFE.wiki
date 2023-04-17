## Client error handling
예측 가능한 에러
- 인증에러
- API응답의 상태 코드로 예측할 수 있는 에러 (401(권한에러), 403 forbidden, 없는 페이지 접근(404)...)
- 악의적인 목적으로 접근했을 때 이를 보완하는 코드가 프로그램에 내재되어 있지 않은 경우

예상이 불가능한 에러
- 서비스 장애
- 네트워크 에러
- 너무많은 사람들이 몰려 일시적인 네트워크가 불안정한 상황에서 발생하는 에러
- 500대 에러

모든 상황에 대응하기 어렵지만 예측이 가능한 오류에 대해서는 발생시 사용자에게 에러에 대해 인지시키고 다른 행동을 할 수 있도록 유도하여 서비스에 대한 부정적인 경험을 최소화한다.

### 요청 오류
요청 실패시 useMutaion의 onError옵션을 통해 에러가 발생될 경우 실행될 함수를 설정.
```js
// SignForm.tsx
const createUser = async (userData: SignProps) => {
  const response = await apiPost.CREATE_USER(userData);
  return response;
};

const { mutate, isLoading } = useMutation(createUser, {
    onSuccess: () => {
      router.push(
        {
          pathname: "/sign/signtag",
          query: {
            email: data.email,
          },
        },
        "/sign/signtag",
      );
    },
    onError: ({ response }) => {
      setToast(response.data.message, true);
    },
  });
```

### 유효성검사 오류
사용자의 입력시 유효성 검사를 실시하여 실패했을 경우 에러메시지를 보여준다.  
validation함수는 사용자 입력에서 예상할 수 있는 오류에 대한 처리를 담당한다.
```js
// create - index.tsx
const validation = (data: CreateState) => {
    const numberCheck = /[0-9]/g;
    let isNotTag;
    if (typeof data.tag === "string" && data.tag.length > 0) {
      isNotTag = data.tag.includes(" ")
        ? true
        : !data.tag
            ?.toString()
            .trim()
            .split(" ")
            .every((tag: string) => tag.includes("#"));
    }
    
    if (!numberCheck.test(data.price as string)) {
      return setToast("상품가격을 숫자로 기입해주세요.", true);
    } else if (options.category.name === "카테고리") {
      return setToast("카테고리를 선택해 주세요.", true);
    } else if (isNotTag) {
      return setToast("태그는 공백을 포함할 수 없습니다.", true);
    }
    return true;
  };

  const valid = async (data: CreateState) => {
    if (!validation(data)) return;

    setIsValid(true);

    // s3 upload
    const imageurlList: string[] = [];
    imgsrc.forEach(item => {
      uploadImage(item.file, "products");

      const imageurl = createImageUrl(item.file, "products");
      imageurlList.push(imageurl);
    });
    mutate({ data, imageurlList });
  };
```

### 인증 오류
유저인증에 실패한 경우 로그인을 진행할지 요청을 취소할지 선택할 수 있는 modal을 노출시켰다.
로그인 진행을 선택했을 경우 로그인 화면으로 redirect시킨다.
modal컴포넌트는 여러 컴포넌트에서 재사용이 가능하도록 커스텀 훅으로 만들었고 컴포넌트에서 오류메시지와 실행할 함수를 전달하여 사용할 수 있다.
```js
const clickComment = () => {
  if (!currentUserId) {
    setModal({
      message: "로그인 후 이용 가능합니다.,로그인페이지로 이동할까요?",
      btnText: "로그인 하기",
      submit: goLoginPage,
    });
    return;
  }
  setInput(id, true);
};
```

### Errorboundary
예측할 수 없는 오류에 대한 처리를 위해 만들었다.(모든 오류에 대응할 수 없어서 먼저 가장 빈번하게 발생한다고 생각된 네트워크 에러에 대한 처리에 대한 코드만 추가했다.)
오류 발생시 Errorboundary컴포넌트에서 catch되도록하고 fallback값을 지정해서 보여줄 수도 있고 커스텀 훅으로 만들었던 모달을 띄워 사용자가 재시도 하거나 취소할 수 있다.

```js
class ErrorBoundary extends React.Component<Props, State> {
  constructor(props: Props) {
    super(props);

    this.state = {
      hasError: false,
      axiosError: false,
    };
  }

  static getDerivedStateFromError(error: Error) {
    return { hasError: true };
  }

  componentDidCatch(error: any, errorInfo: ErrorInfo) {
    console.log({ error, errorInfo });

    if (error.code === "ERR_BAD_REQUEST") { 
      if (this.props.setModal)
        this.props.setModal({
          message: "네트워크 오류가 발생했습니다.",
          btnText: "다시시도",
          submit: () => {
            this.setState({ hasError: false });
            window.location.replace("/");
          },
        });
      this.setState({ axiosError: true });
    }
  }

  render() {
    if (this.state.hasError) {
      return this.props.errorFallback;
    }

    return this.props.children;
  }
}

export default ErrorBoundary;
```

+ 추가 에러 대응하기 위해 Sentry를 활용해보기

<br/>

### Reference
- [효율적인 프런트엔드 에러 핸들링](https://jbee.io/react/error-declarative-handling-0/)
- [클라이언트의 사용자중심 예외처리](https://jbee.io/react/error-declarative-handling-2/)
- [Next.js문서 error-handling](https://nextjs.org/docs/advanced-features/error-handling)
- [Error Boundary를 이용하여 효과적으로 에러 처리하기](https://fe-developers.kakaoent.com/2022/221110-error-boundary/)

