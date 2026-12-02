**The sweep exits 2 when GitHub cannot be read** (same PR, from #128) — an incomplete sweep is
neither clean nor a finding. `review_comments` stops swallowing a 403 as an empty comment list,
catching only the 404 that means the number is an issue rather than a pull request, and `config`
skips blank lines and `#` comments.
