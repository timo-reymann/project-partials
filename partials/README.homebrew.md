homebrew-${PROJECT_NAME}
===

<p align="center">
  <img width="300" src="https://brew.sh/assets/img/homebrew-256x256.png">
</p>

[![Standard Readme Style](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)

<p align="center">
HomeBrew formula for <a href="https://github.com/timo-reymann/${PROJECT_NAME}">${PROJECT_NAME}</a>.
  </p>

## Releasing

New versions are released via the pipeline in ${PROJECT_NAME}.

Its achieved by calling `generate.py` with the appropriate parameters.
This will take `formula.template` and manipulate it with builtin python `string.Template` to generate the formula ruby file.

Afterwards simply pushing the changes.

## Contributing
Contributions to the formula happen in the [source project](https://github.com/timo-reymann/${PROJECT_NAME}).

## License
This project is licensed under the terms of the [LICENSE](./LICENSE) file.
