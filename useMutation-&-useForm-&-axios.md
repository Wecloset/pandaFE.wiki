# **1. 오류 내용**

```tsx
const onSubmit = handleSubmit(data => {
    axiosPost(
      "/api/sign",
      {
        email: data.email,
        password: createHashedPassword(data.password),
      },
      router,
      "/signtag",
    );
  });
```

- useForm 에서 onSubmit 을 하기 때문에 안에 존재하는 data 는 함수 외부에서 사용할 수 없다…
- 그러면 방법이 두개가 있는 함수 외부로 변수를 넘기거나 or 함수 내부의 data 를 외부에 할당하는 방법이있는데 어찌어찌 하면될까.
- 사실 chatgpt 에다가 물어볼려고했는데 서버도 다운대구, 어제 물어봤을 때 해결이 안댐.
- 그렇기에 이러쿵 저러쿵 하나하나 해보는게 답이다!
- useMutation 을 사용하기로 한 이유
    - useMutation 을 사용하는 이유는 isloading 으로 loading spinner 처리, 데이터를 처리할때 코드를 줄이고 then, catch 를 이용한 에러처리보다는 효율적으로 데이터 처리를 하기위해 사용
    - axios 를 useMutation 내부에 할당하자!
    - useForm 의 handlesubmit 값을 외부로 빼내자!!!

# 2. 오류 해결 작성자

→ 이지훈

→ 오류 해결 기간 : 2023년 2월 21일

# 3.  **원인**

→ useForm 에서 handleSubmit 한 데이터를 외부 useMutation 에 할당은 가능하지만 그렇게 되면 외부에서 사용 불가능

# 4.  **해결**

→ 답은 Really easy 하다

1. 나는 코딩을 하면서 매번 docs 의 장점에 대해서 설명한다 하지만 손이 잘안간다.
2. 영어가 가득해서… 그래도 읽어보았다.

[[useMutation](https://react-query-v3.tanstack.com/reference/useMutation#_top)](https://react-query-v3.tanstack.com/reference/useMutation#_top)

- `mutate: (variables: TVariables, { onSuccess, onSettled, onError }) => void`
    - The mutation function you can call with variables to trigger the mutation and optionally override options passed to `useMutation`.
    - `variables: TVariables`
        - Optional
        - The variables object to pass to the `mutationFn`.
    - Remaining options extend the same options described above in the `useMutation` hook.
    - If you make multiple requests, `onSuccess` will fire only after the latest call you've made.
    
    ⇒ 간단히 설명하면 mutate 안에 데이터를 할당해서 그 할당된 데이터를 사용할 수 있다.
    
    ## 해결과정~~~~
    
    1. handleSubmit 의 데이터를 muate 에 할당해준다!
    
    ```tsx
    <form
      onSubmit={handleSubmit(submitData => mutate({ ...submitData }))}
      className="px-5"
    >
    ```
    
    1. 그러면 처리해준 mutate 안에 있는 데이터 값을 useData 에 저장해서 사용할 수 있다.
    2. 그리고 response 를 return 해주면 axios post 에 대해서 request 할 수 있다.
    3. 그럼 이 request 가 /api/sign 을 호출하게 되고 데이터는 userData가 들어간다.
    
    ```tsx
    const createUser = async (userData: SignProps) => {
        const { data: response } = await axios.post("/api/sign", userData);
        return response;
      };
    
    //Front
    ```
    
    ```tsx
    import type { NextApiRequest, NextApiResponse } from "next";
    import client from "../../lib/client";
    import createHashedPassword from "../../lib/hash";
    
    const userSign = async (req: NextApiRequest, res: NextApiResponse) => {
      const { email, password } = req.body;
      if (req.method === "POST") {
        try {
          const signUser = await client.user.create({
            data: {
              email,
              password: createHashedPassword(password),
            },
          });
          res.status(201).json({ message: "회원정보 저장 완료되었습니다" });
        } catch {
          res.status(500).json({ message: "회원가입을 실패했습니다" });
        }
      }
    };
    
    export default userSign;
    
    // Back
    ```
    
    1. 마지막으로 useMutation 을 이용해서 createUser 와 { success 와 error } 을 인자로 넣어주면 데이터가 잘 post 된다.
        
        ```tsx
        const { mutate, isLoading } = useMutation(createUser, {
            onSuccess: ({ message }) => {
              alert(message);
              router.replace("/signtag");
            },
            onError: ({ response }) => {
              alert(response.data.message);
            },
          });
        ```
        
    2. 그리고 isloading 을 사용하게 되면 loading spinner 을 이용해 로딩처리하기가 쉽다