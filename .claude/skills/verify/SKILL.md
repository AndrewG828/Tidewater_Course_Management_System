---
name: verify
description: Run the Flask course API and drive its endpoints over HTTP against a real SQLite database. Use to prove any change to the app or its dependencies works.
---

# Verify

No test suite. Use Python 3.10: the pinned packages fail to import on 3.14. The `dockerfile` uses Python 3.7; the Docker build has not been verified.

## Setup

```bash
cd src
uv venv --python 3.10 /tmp/cms-venv
VIRTUAL_ENV=/tmp/cms-venv uv pip install -r requirements.txt
```

## Drive

From `src/`, with no `instance/cms.db` so ids start at 1. The environment below keeps AWS credentials out, so nothing reaches S3.

```bash
env -u AWS_ACCESS_KEY_ID -u AWS_SECRET_ACCESS_KEY -u AWS_SESSION_TOKEN \
  AWS_SHARED_CREDENTIALS_FILE=/dev/null AWS_EC2_METADATA_DISABLED=true NAME=Verify \
  /tmp/cms-venv/bin/python app.py >/tmp/cms.log 2>&1 & SERVER=$!
sleep 4; B=http://127.0.0.1:8000
c(){ curl -s -H 'Content-Type: application/json' -w ' [%{http_code}]\n' "$@"; }
c $B/
c -X POST $B/api/courses/ -d '{"code":"CS 1998","name":"Intro to Backend"}'
c -X POST $B/api/users/ -d '{"name":"Ada","netid":"al1"}'
c -X POST $B/api/courses/1/add/ -d '{"user_id":1,"type":"student"}'
c -X POST $B/api/courses/1/assignment/ -d '{"title":"PA1","due_date":1800000000}'
c -X POST $B/api/assignments/1/ -d '{"title":"PA1b"}'
c $B/api/courses/1/
curl -s -w ' [%{http_code}]\n' $B/api/assignments/1/submit/ -F user_id=1 -F content=@requirements.txt
c -X POST $B/api/courses/1/drop/ -d '{"user_id":1}'
c -X DELETE $B/api/courses/1/
kill $SERVER; pkill -f "cms-venv/bin/python app.py"
```

Pass: 201 for the new course, 200 for the rest, and the course shows the student and renamed assignment. The submit call returns `AWS credentials not found`, which is expected here. Add calls for whatever you changed, and delete `instance/` afterwards.

Submitting and grading need a real S3 bucket and credentials, so they are unverified. Ask before using any.

Known failure: adding a user to a course that does not exist returns a 500.
