---
tags:
aliases:
created: 2026-04-09 11:11:50
modified: 2026-04-09 11:11:51
visit-later: true
parent:
uid:
---
Don't use `pip` directly since you're using `uv`. Here's the correct sequence:

**First, export your production dependencies:**

```bash
uv export --no-dev --no-hashes -o requirements.txt
```

`--no-dev` excludes pytest, pytest-mock, coverage — none of that belongs in Lambda. `--no-hashes` makes the file compatible with plain `pip install`.

**Then package for Lambda:**

```bash
# Install dependencies into package folder
pip install -r requirements.txt -t ./package

# Copy your src/ folder and lambda handler
cp -r src/ ./package/src/
cp lambda_handler.py ./package/

# Zip it all up
cd package
zip -r ../lambda_deployment.zip .
cd ..
```

**Then upload:**

```bash
aws lambda update-function-code \
  --function-name facebook-odoo-lead-pipeline \
  --zip-file fileb://lambda_deployment.zip
```

Or just upload `lambda_deployment.zip` manually through the AWS console.

---

One thing worth adding — put this in a script so you never have to remember it:


```bash
touch deploy.sh
chmod +x deploy.sh
```

```bash
#!/bin/bash
rm -rf package lambda_deployment.zip
uv export --no-dev --no-hashes -o requirements.txt
pip install -r requirements.txt -t ./package
cp -r src/ ./package/src/
cp lambda_handler.py ./package/
cd package && zip -r ../lambda_deployment.zip . && cd ..
echo "Done — lambda_deployment.zip ready"
```

Then every future deployment is just `./deploy.sh`. Your DevOps engineer will appreciate it too.