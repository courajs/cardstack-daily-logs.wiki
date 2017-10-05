# Goal
Finish local module linking today

# Workday notes
Ok, after [extending `tar-fs`][tar-pr] to allow more complex archive manipulation, I managed to create a good context archive, suitable for piping to `docker build`. The code is in [its own repo][tarbaby], but should be easy to pull into cardstack.




[tar-pr]: https://github.com/mafintosh/tar-fs/pull/65
[tarbaby]: https://github.com/courajs/tarbaby/blob/master/subdir/app/tar.js