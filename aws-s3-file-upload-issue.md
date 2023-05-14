aws s3에 이미지 파일을 업로드하는 과정에서 겪었던 오류들과 해결과정에 관한 기록!

## 원인과 해결방법
### 1.prisma의 공식블로그 s3 파일업로드 부분을 참고 시도

https://www.prisma.io/blog/fullstack-nextjs-graphql-prisma-4-1k1kc83x3v#using-aws-s3-to-add-support-for-image-upload

블로그에 나온 방식은 presigned post방식이다.
👉 [presigned post관련 블로그 내용](https://blog.hoseung.me/2021-07-26-s3-image-upload/)

파일 업로드 이벤트시 쿼리를통해 file을 보낸뒤 → createPresignedPost메소드를 실행하고, → 리턴받은 field와 url을 활용하여 클라이언트에서 formData객체를 생성한 후 s3에 post요청을 보냄.

```js
// server
const post = await s3.createPresignedPost({
      Bucket: process.env.AWS_S3_BUCKET_NAME,
      Fields: {
        key: req.query.file,
        "Content-Type": `image/jpeg`,
      },
      Expires: 60, // seconds
      Conditions: [
        ["content-length-range", 0, 5048576], // up to 1 MB (10 MB -> 10485760)
        ["starts-with", "$Content-Type", "image/"],
      ],
    });

// client
const fetchImage = async (file?: any) => {
	const response = await axios.post(`/api/upload-image?file=${file}`)
	const presigned = await response.data;
	const formData = new FormData();
	
	Object.entries(presigned.fields).forEach(([key, value]) =>
	  // @ts-ignore
	  formData.append(key, value)
	);
	formData.append("Content-Type", file.type);
	formData.append("file", file);
	axios.post(presigned.url, formData);
}
```

→ 405 (Method Not Allowed)에러가 발생🥲

<img width="954" alt="스크린샷 2023-02-14 오후 2 45 04" src="https://user-images.githubusercontent.com/90922593/235632787-1ee590f0-e4ca-4709-920d-3b65ef67c81c.png">

<br/>

### 2.aws s3 bucket의 CORS 정책을 수정

type이 'cors'인것을 보고 CORS부터 수정해보았다.

<img width="799" alt="스크린샷 2023-02-14 오후 10 36 21" src="https://user-images.githubusercontent.com/90922593/235633088-4ebf57c1-4621-4d3a-9a13-1805bac9dad6.png">

→ axios에러가 발생했다.

서버에서 다시 업로드를 시도했다.

```js
// upload-image.ts
export default async function handler(req: NextApiRequest, res: NextApiResponse) {
	const file = req.query.file
	try {
		const s3 = new aws.S3({
      accessKeyId: process.env.AWS_KEY,
      secretAccessKey: process.env.AWS_SECRET_KEY,
      region: process.env.AWS_REGION,
    });

    aws.config.update({
      accessKeyId: process.env.AWS_KEY,
      secretAccessKey: process.env.AWS_SECRET_KEY,
      region: process.env.AWS_REGION,
      signatureVersion: "v4",
    });

		const key = `${Date.now()}-${file}`;

		const bucketParams = {
			Bucket: process.env.AWS_S3_BUCKET_NAME,
			key: key,
			ACL: "public-read",
			Body: file
		}

		const post = await s3.upload(bucketParams).promise();
		
		return res.status(200).json(post)
	}
	catch (err) {
		console.log(err)
	}
}
```

→ 결과

<img width="946" alt="스크린샷 2023-02-14 오후 10 59 16" src="https://user-images.githubusercontent.com/90922593/235635488-04f0858d-98eb-4688-90ab-06ad80290819.png">
200이라 성공한줄 알았지만 업로드된 파일의 url을클릭했을 때 검은화면만 나오고 이미지가 제대로 업로드되지 않았음을 확인했다.

<br/>

### 3.또 다른 해결방법 추가

구글링 중 비슷한 상황의 질문을 발견했고 해결방법. 
- Body에 base64 문자의 형식을 넣어야한다.
- upload메서드가 아닌 putObject를 써야한다.
- ContentType을 'image/jpeg'로 지정해야 다운로드 받지않고 브라우저에서 열 수 있다.

코드 수정 후

<img width="456" alt="스크린샷 2023-02-14 오후 5 13 07" src="https://user-images.githubusercontent.com/90922593/235635941-83b5581c-1379-47a7-acfa-b0330d78d729.png">

→ 결과는??? 똑같았다..

<br/>

### 4.공식문서를 참고해 클라이언트측 코드로 수정

aws s3의 공식문서로 돌아가서 관련내용을 전부 찾아봤다.. 👉 [AWS SDK for JavaScript](https://docs.aws.amazon.com/ko_kr/sdk-for-javascript/v3/developer-guide/welcome.html)

그 후 수정한 코드이다.(클라이언트 쪽!)

```js
const s3Client = new S3Client({ region: "ap-northeast-2" });

const ext = file.type.split("/")[1];
const key = `products/${v4().replaceAll("-", "")}.${ext}`; // key도 uuid설치해서 고유id로 수정.

const bucketParams = {
  Bucket: "panda-products",
  Key: key,
  Body: file,
  ContentType: "image/jpeg",
  ACL: "public-read",
};

try {
  const data = await s3Client.send(new PutObjectCommand(bucketParams));
  console.log("Success", data);
  return data;
} catch (err) {
  console.log("Error", err);
}
```

→ 또 에러😠

<img width="953" alt="스크린샷 2023-02-14 오후 11 14 34" src="https://user-images.githubusercontent.com/90922593/235639410-74f2d39e-20b1-4873-a5f3-cdebeac02647.png">
Credential이 없다고 한다.

```js
const s3Client = new S3Client({
  region: region,
  credentials: {
    accessKeyId: accessKey,
    secretAccessKey: secretKey,
  },
});
```
Credential을 추가. 

이때 생성해둔 env파일에서 값을 읽어오지 못하는 문제가 있었는데 서버사이드에서 먼저 env파일을 읽은 후 컴포넌트에 props로 보내주는식으로 해결을 했다.

```js
export const getStaticProps = async () => {
  const REGION = process.env.AWS_REGION ? process.env.AWS_REGION : null;
  const ACCESS_KEY = process.env.AWS_KEY ? process.env.AWS_KEY : null;
  const SECRECT_KEY = process.env.AWS_SECRET_KEY
    ? process.env.AWS_SECRET_KEY
    : null;

  return {
    props: {
      region: REGION,
      accessKey: ACCESS_KEY,
      secretKey: SECRECT_KEY,
    },
  };
};
```

>**credential관련 내용추가**  
env환경변수 파일을 읽을 수 없는 이유는 기본적으로 node.js환경에서만 사용이 가능하기 때문이다.  
서버와 브라우저 모두에서 환경변수를 사용하려면, 변수명 앞에 "NEXT_PUBLIC_" 을 붙여줘야 한다!  
👉[브라우저에 환경변수 노출](https://nextjs.org/docs/pages/building-your-application/configuring/environment-variables#exposing-environment-variables-to-the-browser)

→ 결과는... 

성공이다!

<img width="900" alt="스크린샷 2023-02-14 오후 11 19 40" src="https://user-images.githubusercontent.com/90922593/235639724-72f6dabf-ee6e-46de-94ba-4c360a1b0d88.png">

드디어 s3 bucket에 잘 업로드되고 url을 클릭했을 때 브라우저에서 이미지가 잘 뜨는것을 확인할 수 있었다🥲👍

