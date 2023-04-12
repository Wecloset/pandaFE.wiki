## Infinite Scrolling

룩북 페이지에서는 선택한 게시물이 최상단에 뜨고 아래로 가져오는 게시물들에 무한 스크롤을 적용하여 데이터를 한꺼번에 불러오지 않도록 했다. Prisma와 React-query문서에서 Infinite Scrolling관련 내용들을 참고하여 적용했다.

### cursor-based-pagination
리액트 쿼리의 `useInfiniteQuery`과 함께 prisma client를 이용해 데이터를 로드하기 위해서 prisma  `cursor-based-pagination`기능을 함께 적용해야 한다.

- `cursor`는 데이터 리스트의 시작 포인터로 데이터를 어디서부터 로드할 것인지에 대한 특정 id의 정의이다. (게시물은 각각 고유한 id를 가지고 있다.)

- cursor는 `useInfiniteQuery`의 2번째 옵션인 콜백 함수의 파라미터 객체로 전달되고 요청query로 전달된다.

- 반환된 posts의 길이가 가져올 게시물 개수보다 적으면 현재 반환되는 게시물 리스트의 마지막 id를 nextId로 반환한다.(nextId=cursor)
 
- `cursorQuery`는 최초 데이터를 구분하기 위한 변수. `pageParam`이 기본값을 가질때('1') skip = 0, cursorId = 1이 된다. 

- `cursorQuery`가 undefined가 아니라면 skip이 1이므로 이전에 반환했던 데이터의 다음 id부터 가져온다.


```js
const getPosts = async (req: NextApiRequest, res: NextApiResponse) => {
  const { cursor } = req.query; // 시작 포인터
  const { lookbookId } = req.body;
  const take = 3; // 로드할 게시물의 개수
  const cursorQuery = (cursor as string) === "1" ? undefined : cursor; 
  const skip = cursorQuery ? 1 : 0; // cursor에서 건너뛸 데이터 개수
  const cursorId = cursorQuery ? { id: parseInt(cursor as string) } : { id: 1 }; 

  if (req.method === "POST") {
    try {
      // get 3posts
      const posts = await client.look.findMany({
        skip,
        take,
        cursor: cursorId,
        where: {
          NOT: { id: +lookbookId },
        },
        include: { ... },
      });
      const nextId = posts.length < take ? undefined : posts[take - 1].id; 
      res.status(200).json({ posts, nextId });
    } catch (err) {
      res.status(400).end();
    }
  }
};
export default getPosts;
```

### useInfiniteQuery
- fetchNextPage: 실제로 호출될 함수. 함수가 호출되면 `useInfiniteQuery`의 콜백함수가 실행된다.
- hasNextPage: `getNextPageParam`의 값이 undefined가 아니면 true를 반환한다.
- getNextPageParam: 로드할 데이터가 존재할 때 사용됨. 반환된 값은 다음요청에 콜백 함수의 파라미터로 전달된다.

### intersection-observer
`react-intersection-observer`의 `useInview`객체는 자바스크립트의 `IntersectionObserver`에서 파생된 hook으로 요소의 모니터링을 돕는다.
- ref: 관찰할 특정 DOM요소를 ref로 지정할 수 있다.
- inView: 뷰포트의 끝에 도달하면 true를 반환한다.

```js
const getAllPost = ({ pageParam = "" }: { pageParam: string }) => {
    const response = apiPost.GET_ALL_POST(lookbookId as string, pageParam);
    return response;
  };

  const {
    data: posts,
    isLoading: isFetching,
    fetchNextPage,
    hasNextPage,
  } = useInfiniteQuery(
    "posts",
    ({ pageParam = 1 }) => getAllPost({ pageParam }),
    {
      getNextPageParam: lastPage => lastPage?.nextId ?? false,
      enabled: !!lookbookId, 
      notifyOnChangeProps: "tracked",
    },
  );

  useEffect(() => {
    if (inView && hasNextPage) {
      fetchNextPage(); 
    }
  }, [inView]);
```

## References
- [Prisma cursor-based-pagination](https://www.prisma.io/docs/concepts/components/prisma-client/pagination#cursor-based-pagination)
- [Infinite Queries](https://tanstack.com/query/v4/docs/react/guides/infinite-queries)
- [react-intersection-observer](https://www.npmjs.com/package/react-intersection-observer)
