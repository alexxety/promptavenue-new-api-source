# PromptAvenue New API source

This bundle contains New API `v1.0.0-rc.52` (upstream commit
`04dfcbb7128982d78b63a2ecb15f6d20c7305f44`) for PromptAvenue release
commit `712ee59c7fa899b879e3d935372e740ee54303d2`.
See `LICENSE` for the GNU Affero General Public License, version 3.

The `new-api/` tree already includes the release patches, in this order:
`slice1`, `slice3`, `stripe-a`, `client-model`, `signin`, `card`, `sanctions`,
`posthog`, `payg-chat-release`, `admin-tailnet`, `signin-key-issue`.

Build the release image from the extracted directory with Docker Buildx:

```sh
docker buildx build --platform linux/amd64 --load \
  --build-context upstream=./new-api --target deepseek-barrier-gateway \
  -t promptavenue-new-api:712ee59 .
```

To recreate the source tree from the pinned upstream archive:

```sh
state="$(mktemp -d)"
PA_S3_STATE="$state" sh ./upstream.sh card
for layer in payg-chat-release admin-tailnet signin-key-issue; do
  git -C "$state/upstream-card" apply "$PWD/patches/new-api/$layer.patch"
done
```

## Download

Source archives for each deployed release are attached to the GitHub releases of this repository.
