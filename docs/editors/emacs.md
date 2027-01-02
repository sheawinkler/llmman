# Emacs with gptel

With [MELPA](https://melpa.org/#/getting-started) enabled, run `M-x package-install RET gptel RET`.
Start `llmman serve` if needed and pick a chat model from `llmman list`.

Add this to your init file, replace both model names and evaluate it.
[gptel](https://github.com/karthink/gptel) takes Lisp symbols here. Keep the
slashes and colon as printed, without double quotes or escapes.

```elisp
(require 'gptel)
(setq gptel-model 'docker.io/ai/qwen2.5:3b
      gptel-backend
      (gptel-make-openai "llmman"
        :host "127.0.0.1:17434" :protocol "http"
        :key "llmman" :stream t
        :models '(docker.io/ai/qwen2.5:3b)))
```

Any `:key` works unless you enabled [authentication](../api.md#authentication).
Then use one of the daemon's keys.

- Run `M-x gptel`. In the chat buffer, type a question and run `M-x gptel-send`.
- Use `M-x gptel-menu` to choose a model or change request settings.
- Select a paragraph and run `M-x gptel-rewrite`. Describe the edit and press RET.
  With point in the suggestion, press `C-c C-a` to accept or `C-c C-k` to reject.

The first answer can take longer while the model loads. Check `llmman ps` to
see when it's ready and `llmman log -n 2` to see both requests.

## Refresh the model list

If your local daemon doesn't require a key, add this after the setup above.
Run `M-x my-llmman-refresh` after pulling a model to update `gptel-menu`
without editing your init file. It contacts llmman only when you run it.

```elisp
(require 'url)
(defun my-llmman-refresh ()
  (interactive)
  (let ((url-request-extra-headers '(("Authorization" . "Bearer llmman")))
        (url "http://127.0.0.1:17434/v1/models"))
    (with-current-buffer (or (url-retrieve-synchronously url t t 5)
                             (user-error "Cannot reach llmman"))
      (unwind-protect
          (progn
            (unless (eq url-http-response-status 200) (user-error "Cannot list models"))
            (goto-char url-http-end-of-headers)
            (setf (gptel-backend-models (gptel-get-backend "llmman"))
                  (or (mapcar (lambda (m) (intern (gethash "id" m)))
                              (gethash "data" (json-parse-buffer)))
                      (user-error "No models found"))))
        (kill-buffer)))))
```
