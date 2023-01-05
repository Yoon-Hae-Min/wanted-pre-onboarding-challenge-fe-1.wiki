setState를 사용할시에 비동기적으로 랜더링이 일어난다 setState(()⇒{})으로 작업을 할때도 값을 가져오는것은 동기적으로 가져오지만 실제로 업데이트를 하는 과정에서는 비동기적 작업이 일어나게 된다

```tsx
const [isError, errorOn, errorOff, isNoError] = useError({
    email: false,
    password: false,
  });

const vaildate = () => {
    !isEmailRep(email) ? errorOn('email') : errorOff('email');
    !isPasswordRep(password) ? errorOn('password') : errorOff('password');
isNoError() && mutate({ email, password });
  };
```

errorOn이라는 함수가isError state를 업데이트 해준다 여기서는 email,password 유효성 검사후 isError값을 알맞게 true false로 세팅한다.

isNoError는 에러가 하나라도 있으면 false를 에러가 모두 false라면 true를 return해준다.

문제는 여기서 발생한다 isNoError는 isError라는 state값을 가지고 판단하게 되는데 위의 errorOn Off부분의 함수가 비동기적으로 실행되기 때문에 isNoError는 업데이트전 isError 값을 가져오게 된다.

해결방법

```tsx
const validate = () => {
    let isValidate = true;
    if (!isEmailRep(email)) {
      errorOn('email');
      isValidate = false;
    } else {
      errorOff('email');
    }

    if (!isPasswordRep(password)) {
      errorOn('password');
      isValidate = false;
    } else {
      errorOff('password');
    }
    return isValidate;
  };
```

isError state를 직접적으로 사용하지 않고 새로운 함수로 뺀후 flag 변수를 두는 방법으로 해결하였다

리펙토링ver

```tsx
const useError = <T extends object>(initialState: T): [T, <P extends keyof T>(target: P, bool: boolean) => boolean] => {
  const [isError, setIsError] = useState(initialState);

// ErrorOn ErrorOff에서 setError로 변경
  const setError = <P extends keyof T>(target: P, bool: boolean) => {
    setIsError((pre) => ({ ...pre, [target]: bool }));
    return bool;
  };

  return [isError, setError];
};
```

```tsx

const isFormValidate = () => {
    return [setError('email', !isEmailValidate(email)), setError('password', !isPasswordValidate(password))];
  };

const signInSubmit = (event: FormEvent<HTMLFormElement>) => {
    event.preventDefault();
    !isFormValidate().includes(true) && mutate({ email, password });
  };
```

useError hook의 동작을 바꾸어서 해결했다 on off기능 말고 직접 set을 할수 있도록 설정하였다.

먼저 setError를 설정한 값을 return해주어 변경된 값을 가져오게 하였다. 이 결과를 배열로 return하고 배열에서 하나라도 true가 있다면 에러가 있다는 말이니 submit을 막고 모두 false가 되면 submit을 하도록 설정하였다.