## Client error handling
try, catch문을 사용하여 에러를 캐치하고 사용자에게 알맞은 에러 메시지 팝업을 보여줄 수 있도록 한다.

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

### 유저 인증 오류
유저인증에 실패한 경우 modal을 보여주고 로그인을 진행할지 요청을 취소할지 선택할 수 있도록 한다.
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


