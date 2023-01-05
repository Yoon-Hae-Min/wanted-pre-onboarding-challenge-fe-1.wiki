한국어로 낙관적 업데이트라는 말로 데이터를 전송하고 받아오기전에 업데이트된 데이터가 적용됐다고 가정하고 데이터를 업데이트 시켜주는것이다.

통신이 느린곳에서도 바로 업데이트 되니 향상된 UX를 경험할수 있다.

[공식문서](https://tanstack.com/query/v4/docs/react/guides/optimistic-updates)

```tsx
import { useMutation, useQueryClient } from 'react-query';
import { TodoForm, TodosSuccess } from '../../types/main';
import { postTodo } from '../../api/main';
import { AxiosResponse } from 'axios';
const useTodoMutation = () => {
  const queryClient = useQueryClient();
  return useMutation(postTodo, {
    onMutate: async (newTodo: TodoForm) => {
      await queryClient.cancelQueries({ queryKey: ['todos'] });
      const previousTodos = queryClient.getQueryData<AxiosResponse<TodosSuccess>>(['todos']);
      if (previousTodos) {
        queryClient.setQueryData<AxiosResponse<TodosSuccess>>(['todos'], {
          ...previousTodos,
          data: {
            data: [
              ...previousTodos.data.data,
              { ...newTodo, id: 'loading', createdAt: Date.now().toString(), updatedAt: Date.now().toString() },
            ],
          },
        });
      }
      return { previousTodos };
    },
    onError: (err, newTodo, context) => {
      if (context?.previousTodos) {
        queryClient.setQueryData<AxiosResponse<TodosSuccess>>(['todos'], context.previousTodos);
      }
    },
    onSettled: () => {
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });
};

export default useTodoMutation;
```

### onMute:

api fetch 이전에 실행시키는 함수이다. 낙관적 업데이트의 핵심은 api가 정상적으로 이루어졌다고 가정한후에 데이터를 업데이트 시키는 것이다 따라서 이 부분에 수동으로 데이터를 입력해주어서 정상적으로 요청이 된것처럼 작동하게한다.

**코드 작동**

1. 이전 데이터를 스냅샷 찍는다  ⇒ `previousTodos`
2. 수동으로 데이터를 업데이트 시킨다. ⇒ `queryClient.setQueryData`
3. 스냅샷을 context로 저장해 HTTP통신이 완료되고 처리하도록 한다. `return {previousTodos}`

### onError:

api가 실패시에 기존 상태로 되돌려야 한다. 2번에서 찍은 스냅샷의 상태로 데이터를 돌린다

1. context로 기존에 찍어둔 스냅샷을 불러온다
2. `queryClient.setQueryData` 기존데이터로 덮어씌운다

### onSettled:

api가 실패하던 성공하던 일단 정상적으로 api를 받아와야한다

1. 실제 데이터를 불러온다 `queryClient.invalidateQueries`