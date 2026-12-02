# OCBL470 - Manage IAM Basic Roles

Everything runs in the lab's built-in terminal. Paste one block at a time, top to bottom.

## Known lab traps/bugs (read first)

1. The lab stores the project and bucket name in environment variables. If the terminal reconnects or you open a new tab, they are gone and every later command breaks with an empty bucket name. This version saves the values to files instead, so they survive.
2. After granting roles in Task 3, permissions take 60-90 seconds to become active. Running Task 4 too early gives a permission error. The Task 4 block waits for you. If it still fails, wait one more minute and paste it again.
3. In Task 5 the last two commands (upload and delete as the tester) MUST fail with a 403 error. That is the correct result, not a mistake. Do not try to fix it.
4. The lab assumes you are signed in as a temporary service account and hard-codes the `serviceAccount:` prefix. The Setup block checks your account and picks the right prefix automatically.
5. Do not skip the Setup block. Every later block reads from the files it creates.
6. The checker lags. If a checkpoint is not green, wait 30-60 seconds and click again.

## Setup (covers Task 1)

```bash
gcloud config get-value project > ~/project
gcloud config get-value account > ~/student
echo logs-bucket-`cat ~/project` > ~/bucket
echo developers-sa@`cat ~/project`.iam.gserviceaccount.com > ~/devsa
echo testers-sa@`cat ~/project`.iam.gserviceaccount.com > ~/testsa
grep -q gserviceaccount ~/student && echo serviceAccount > ~/kind || echo user > ~/kind
head ~/project ~/student ~/bucket ~/devsa ~/testsa ~/kind
```

You should see six values, none empty: project ID, your lab account, `logs-bucket-<project>`, the two service account emails, and `serviceAccount` (or `user`).

## Task 2. Create service accounts and a storage bucket

```bash
gcloud iam service-accounts create developers-sa --display-name="Developers Service Account"
gcloud iam service-accounts create testers-sa --display-name="Testers Service Account"
gcloud storage buckets create gs://`cat ~/bucket`
echo "Initial log entry." > initial-log.txt
gcloud storage cp initial-log.txt gs://`cat ~/bucket`/initial-log.txt
gcloud iam service-accounts list --format="value(email)" | grep -c -e developers-sa -e testers-sa
gcloud storage ls gs://`cat ~/bucket`
```

You should see `2`, then one line ending in `initial-log.txt`.

Check my progress: Create service accounts and a storage bucket

## Task 3. Grant IAM roles

Let your own account impersonate both service accounts:

```bash
gcloud iam service-accounts add-iam-policy-binding `cat ~/devsa` \
  --member="`cat ~/kind`:`cat ~/student`" \
  --role="roles/iam.serviceAccountTokenCreator"
gcloud iam service-accounts add-iam-policy-binding `cat ~/testsa` \
  --member="`cat ~/kind`:`cat ~/student`" \
  --role="roles/iam.serviceAccountTokenCreator"
gcloud iam service-accounts get-iam-policy `cat ~/devsa` | grep -c serviceAccountTokenCreator
gcloud iam service-accounts get-iam-policy `cat ~/testsa` | grep -c serviceAccountTokenCreator
```

You should see `1` twice at the end.

Give the developers full object control and the testers read-only on the bucket:

```bash
gcloud storage buckets add-iam-policy-binding gs://`cat ~/bucket` \
  --member="serviceAccount:`cat ~/devsa`" \
  --role="roles/storage.objectAdmin"
gcloud storage buckets add-iam-policy-binding gs://`cat ~/bucket` \
  --member="serviceAccount:`cat ~/testsa`" \
  --role="roles/storage.objectViewer"
gcloud storage buckets get-iam-policy gs://`cat ~/bucket` | grep -e objectAdmin -e objectViewer
```

You should see two lines: `roles/storage.objectAdmin` and `roles/storage.objectViewer`.

Check my progress: Grant IAM roles

## Task 4. Test access as a developer

All four operations should succeed. The block waits 75 seconds first so the new permissions are active. The impersonation WARNING lines are normal.

```bash
sleep 75
gcloud storage ls gs://`cat ~/bucket` --impersonate-service-account=`cat ~/devsa`
gcloud storage cp gs://`cat ~/bucket`/initial-log.txt ./dev-copy.txt --impersonate-service-account=`cat ~/devsa`
echo "New content from dev" > dev-upload.txt
gcloud storage cp dev-upload.txt gs://`cat ~/bucket`/dev-upload.txt --impersonate-service-account=`cat ~/devsa`
gcloud storage rm gs://`cat ~/bucket`/dev-upload.txt --impersonate-service-account=`cat ~/devsa`
ls dev-copy.txt; gcloud storage ls gs://`cat ~/bucket`
```

You should see `dev-copy.txt`, then only `initial-log.txt` left in the bucket (the upload was created and removed). If you got a permission error instead, wait one minute and paste the block again.

Check my progress: Test access as a developer

## Task 5. Test access as a tester

Read operations (should succeed):

```bash
gcloud storage ls gs://`cat ~/bucket` --impersonate-service-account=`cat ~/testsa`
gcloud storage cp gs://`cat ~/bucket`/initial-log.txt ./tester-copy.txt --impersonate-service-account=`cat ~/testsa`
ls tester-copy.txt
```

You should see the bucket listing with `initial-log.txt`, then `tester-copy.txt`.

Write and delete (MUST fail):

```bash
echo "New content from tester" > tester-upload.txt
gcloud storage cp tester-upload.txt gs://`cat ~/bucket`/tester-upload.txt --impersonate-service-account=`cat ~/testsa`
gcloud storage rm gs://`cat ~/bucket`/initial-log.txt --impersonate-service-account=`cat ~/testsa`
gcloud storage ls gs://`cat ~/bucket`
```

You should see two errors, one mentioning `storage.objects.create` and one mentioning `storage.objects.delete`, then the bucket still holding only `initial-log.txt`. That proves the tester is read-only.

Task 5 has no checkpoint. The lab has no quiz.
