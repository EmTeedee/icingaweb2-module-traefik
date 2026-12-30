# Contributing

Thanks for helping! Issues and pull requests are welcome.

This project is released under the [MIT License](LICENSE.md). By contributing you confirm
that you wrote the contribution or have the right to submit it, and that it is licensed
under the same terms.

## Pull requests

* Say what you changed, why, and what you tested.
* Never include real host names, URLs or credentials of your Traefik or Icinga setup.
* CI runs a PHP syntax check (7.4 to 8.3), PHP_CodeSniffer and Phan. To run the last two
  locally:

```
composer install
vendor/bin/phpcs
vendor/bin/phan
```

## AI use policy

Use whatever tools you like, including AI assistants. You remain the author: review and
understand what you submit.

Every pull request description must state clearly and completely:

* which AI tools you used (ideally also the model and provider), and
* what you used them for.

This is about significant parts of a pull request being generated or reworked by AI, in
code or documentation. Code completion (even AI powered) and spell checking do not count.
If you used no AI, say so or write "none".

Modelled on the
[AI policy for pull requests of Opencast](https://docs.opencast.org/develop/developer/participate/development-process/).
