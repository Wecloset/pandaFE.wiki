## 관심사 분리
여러 컴포넌트에서 중복적으로 사용되는 로직은 따로 커스텀 훅으로 만들어 사용하고 관리하도록 했다.

컴포넌트에서 로직을 분리하여 가독성, 유지보수성을 높히고 선언적으로 호출하여 사용할 수 있도록 만들었다.

파라미터로 기본값과 옵션값을 전달해서 설정할 수 있도록 했으며 가능한 호출시 제한을 두지 않게 만들 수 있는 방법에 대한 고민을 하면서 만들었다.  

### useSlide
슬라이드 캐러셀 형식이 배너나 상세페이지 이미지등에 중복적으로 활용되면서 슬라이드가 동작하는 로직을 분리하여 재사용이 가능하도록 만든 커스텀 훅.  
호출시 기본값으로 이미지 리스트와 classes(tailwind 사용시 x축으로 움직이는 px을 설정하는 리스트가 필요하기 때문에 추가.)를 전달한다. 기본적으로 무한루프로 동작하게 만들었고 자동으로 넘어가는 슬라이드라면 옵션값으로 slideTime을 설정해서 사용할 수 있다.

```js
const useSlide = ({
  list,
  classes,
  slideTime,
}: {
  list: { id: number; img: string }[] | ProductData[];
  classes: string[];
  slideTime?: number;
}) => {
  const [slideCount, setSlideCount] = useState<number>(1);
  const [translateX, setTranslateX] = useState<string>("");
  const [isMoving, setIsMoving] = useState<boolean>(false);

  const countUp = () => {
    if (isMoving) return;
    setSlideCount(prev => (prev += 1));
    setIsMoving(true);
  };

  const countDown = () => {
    if (isMoving) return;
    setSlideCount(prev => (prev -= 1));
    setIsMoving(true);
  };

  const transitionEnd = () => {
    if (slideCount === list.length + 1) {
      setIsMoving(false);
      setSlideCount(1);
    } else if (slideCount === 0) {
      setIsMoving(false);
      setSlideCount(list.length);
    } else {
      setIsMoving(false);
    }
  };

  useEffect(() => {
    const translate = classes[slideCount];
    setTranslateX(translate);
  }, [slideCount]);

  useEffect(() => {
    if (slideTime) {
      const timer = setTimeout(() => countUp(), slideTime);
      return () => clearTimeout(timer);
    }
  }, [isMoving]);

  return {
    next: countUp,
    prev: countDown,
    transitionEnd,
    translateX,
    isMoving,
    slideNum: slideCount,
  };
};

export default useSlide;
```


### useToast 
useToast는 사용자에게 성공, 실패에 대한 정보를 보여줄 수 있는 토스트ui에 관련된 로직을 담당한다.
setToast로 에러상태에 따라 렌더링할 컴포넌트의 스타일을 다르게 하고 보여줄 내용을 전달할 수 있고, 리턴된 Toast를 컴포넌트에서 사용할 수 있다. useEffect에서 setTimeout으로 ui가 나타났다 사라지도록 했다.
```js
const useToast = () => {
  const [toastValue, setToastValue] = useState<string>("");
  const [isError, setIsError] = useState<boolean>(false);

  const closeModal = () => setToastValue("");

  const setToast = (message: string, error?: boolean) => {
    setToastValue(message);
    !error ? setIsError(false) : setIsError(true);
  };

  const Toast = () => {
    const [isHide, setIsHide] = useState<boolean>(false);

    useEffect(() => {
      if (!isHide) return;
      const timer = setTimeout(() => {
        closeModal();
      }, 1000);
      return () => clearTimeout(timer);
    }, [isHide]);

    useEffect(() => {
      const timer = setTimeout(() => {
        setIsHide(true);
      }, 2000);

      return () => clearTimeout(timer);
    }, []);

    let subText: string[] = [];

    if (toastValue)
      subText = toastValue.includes(",") ? toastValue.split(",") : [toastValue];

    const animationClass = isHide ? "animate-hide" : "animate-popup"; // for tailwind css

    return (
      <>
        {toastValue !== "" ? (
          <div
            className={`${animationClass} fixed top-28 z-50 w-[330px] space-y-3 rounded-md bg-common-black py-5 text-center text-white shadow-lg transition`}
          >
            <div className="flex items-center justify-center gap-2">
              {!isError && 에러가 없을때 렌더링될 부분}
              {isError && 에러발생 시 렌더링될 부분}
              <div>
                {subText.map((text, i) => (
                  <p key={`${text}-${i}`}>{text}</p>
                ))}
              </div>
            </div>
            <button
              className="absolute top-0 right-3 cursor-pointer"
              onClick={closeModal}
            >
              <Icon icon="ic:baseline-clear" />
            </button>
          </div>
        ) : null}
      </>
    );
  };

  return { setToast, Toast };
};

export default useToast;
```
컴포넌트에서 사용할 때는 setToast매개변수로 내용과 에러 유무를 전달할 수 있다.
```js
const { mutate, isLoading } = useMutation(createPost, {
    onSuccess: ({ message }) => {
      setToast(message, false);
      refreshUserInfo();
      setTimeout(() => router.replace("/mypage"), 2500);
    },
    onError: ({ response }) => {
      setToast(response.data.message, true);
    },
  });
```

이밖에 중복으로 사용되는 모달컴포넌트와 이미지 업로드등의 로직을 커스텀 훅으로 분리하여 재사용하도록 만들었다.
- [hooks 살펴보기 🔍](https://github.com/Wecloset/pandaFE/tree/main/src/hooks)




