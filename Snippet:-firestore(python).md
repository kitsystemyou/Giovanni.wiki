Need: env value of `GOOGLE_APPLICATION_CREDENTIALS`

```python
from google.cloud import firestore

db = firestore.Client(project='{projectID}')
# doc_ref = db.collection('group').document('another document')
# doc_ref.set({
#     'first': 'Ada',
#     'last': 'apocalipse',
#     'born': 1815
# })

# users_ref = db.collection('users')
doc_ref = db.collection('users').document('alovelace')
doc = doc_ref.get()
print("got")
# for doc in docs:
#   print(f'{doc.id} => {doc.to_dict()}')

if doc.exists:
    print(f'Document data: {doc.to_dict()}')
else:
    print('No such document!')

print("Done")

```


Eventually 504 error occurred
```
ERROR:    Exception in ASGI application
Traceback (most recent call last):
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/google/api_core/grpc_helpers.py", line 72, in error_remapped_callable
    return callable_(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/grpc/_channel.py", line 1030, in __call__
    return _end_unary_response_blocking(state, call, False, None)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/grpc/_channel.py", line 910, in _end_unary_response_blocking
    raise _InactiveRpcError(state)  # pytype: disable=not-instantiable
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
grpc._channel._InactiveRpcError: <_InactiveRpcError of RPC that terminated with:
        status = StatusCode.DEADLINE_EXCEEDED
        details = "Deadline Exceeded"
        debug_error_string = "UNKNOWN:Deadline Exceeded {grpc_status:4, created_time:"2023-06-04T00:51:13.211444732+09:00"}"
>

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/google/api_core/retry.py", line 191, in retry_target
    return target()
           ^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/google/api_core/timeout.py", line 120, in func_with_timeout
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/google/api_core/grpc_helpers.py", line 74, in error_remapped_callable
    raise exceptions.from_grpc_error(exc) from exc
google.api_core.exceptions.DeadlineExceeded: 504 Deadline Exceeded

The above exception was the direct cause of the following exception:

Traceback (most recent call last):
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/uvicorn/protocols/http/httptools_impl.py", line 435, in run_asgi
    result = await app(  # type: ignore[func-returns-value]
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/uvicorn/middleware/proxy_headers.py", line 78, in __call__
    return await self.app(scope, receive, send)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/fastapi/applications.py", line 276, in __call__
    await super().__call__(scope, receive, send)
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/starlette/applications.py", line 122, in __call__
    await self.middleware_stack(scope, receive, send)
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/starlette/middleware/errors.py", line 184, in __call__
    raise exc
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/starlette/middleware/errors.py", line 162, in __call__
    await self.app(scope, receive, _send)
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/starlette/middleware/cors.py", line 83, in __call__
    await self.app(scope, receive, send)
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/starlette/middleware/exceptions.py", line 79, in __call__
    raise exc
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/starlette/middleware/exceptions.py", line 68, in __call__
    await self.app(scope, receive, sender)
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/fastapi/middleware/asyncexitstack.py", line 21, in __call__
    raise e
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/fastapi/middleware/asyncexitstack.py", line 18, in __call__
    await self.app(scope, receive, send)
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/starlette/routing.py", line 718, in __call__
    await route.handle(scope, receive, send)
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/starlette/routing.py", line 276, in handle
    await self.app(scope, receive, send)
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/starlette/routing.py", line 66, in app
    response = await func(request)
               ^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/fastapi/routing.py", line 237, in app
    raw_response = await run_endpoint_function(
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/fastapi/routing.py", line 163, in run_endpoint_function
    return await dependant.call(**values)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/repo/Giovanni/main.py", line 45, in get_items
    dict_docs = get_documents(user_id, group_id)
                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/repo/Giovanni/gcf.py", line 11, in get_documents
    for c in collections:
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/google/cloud/firestore_v1/document.py", line 457, in collections
    iterator = self._client._firestore_api.list_collection_ids(
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/google/cloud/firestore_v1/services/firestore/client.py", line 1797, in list_collection_ids
    response = rpc(
               ^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/google/api_core/gapic_v1/method.py", line 113, in __call__
    return wrapped_func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/google/api_core/retry.py", line 349, in retry_wrapped_func
    return retry_target(
           ^^^^^^^^^^^^^
  File "/home/minatosingull/.local/share/virtualenvs/Giovanni-No6_rqP6/lib/python3.11/site-packages/google/api_core/retry.py", line 207, in retry_target
    raise exceptions.RetryError(
google.api_core.exceptions.RetryError: Deadline of 60.0s exceeded while calling target function, last exception: 504 Deadline Exceeded
```

