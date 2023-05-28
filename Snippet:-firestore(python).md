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