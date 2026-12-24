# thoughtbot prayers

thoughtbot style and collaboration guides packaged as pray fragments and skills.

Unofficial GitHub fork of [thoughtbot/guides](https://github.com/thoughtbot/guides), converted into [pray](https://github.com/kiskolabs/pray) packages. This repository is not affiliated with or endorsed by the upstream authors.

Upstream text is CC BY 3.0. Attribute thoughtbot, inc. when redistributing. Packaging files are MIT.

Standing rules render into `AGENTS.md`. Situational procedures render as skills under `.agents/skills/`.

## Install pray

```sh
cargo install pray-cli --locked
```

Use pray 1.33.0 or newer.

## Use from a git source

```prayfile
prayfile "1"

source "thoughtbot", git: "https://github.com/Prayfile/thoughtbot-prayers.git", path: "prayers"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "prayfile/getting-started", "~> 0.1", export: "guidance"
  pray "prayfile/overview", "~> 0.1", export: "guidance"
  pray "prayfile/thoughtbot-principles", "~> 0.1", export: "guidance"
end

tree ".agents/skills" do
  pray "prayfile/thoughtbot-principles", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-accessibility", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-android", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-bash", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-code-review", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-css", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-data", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-email", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-erb", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-general", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-git", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-graphql", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-html", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-ios", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-javascript-typescript", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-object-oriented-design", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-open-source", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-postgres", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-product-review", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-production", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-python", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-rails", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-react", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-react-native", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-relational-databases", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-ruby", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-sass", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-security", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-shell", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-software-processes", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-swift", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-tech-stack", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-testing-jest", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-testing-rspec", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-web", "~> 0.1", export: "skill"
  pray "prayfile/thoughtbot-web-performance", "~> 0.1", export: "skill"
end
```

## Use from a path checkout

```prayfile
prayfile "1"

compose "AGENTS.md" do
  pray ".agents/project.md"
  pray "prayfile/getting-started", path: "../thoughtbot-prayers/prayers/getting-started", export: "guidance"
  pray "prayfile/overview", path: "../thoughtbot-prayers/prayers/overview", export: "guidance"
  pray "prayfile/thoughtbot-principles", path: "../thoughtbot-prayers/prayers/thoughtbot-principles", export: "guidance"
end

tree ".agents/skills" do
  pray "prayfile/thoughtbot-principles", path: "../thoughtbot-prayers/prayers/thoughtbot-principles", export: "skill"
  pray "prayfile/thoughtbot-accessibility", path: "../thoughtbot-prayers/prayers/thoughtbot-accessibility", export: "skill"
  pray "prayfile/thoughtbot-android", path: "../thoughtbot-prayers/prayers/thoughtbot-android", export: "skill"
  pray "prayfile/thoughtbot-bash", path: "../thoughtbot-prayers/prayers/thoughtbot-bash", export: "skill"
  pray "prayfile/thoughtbot-code-review", path: "../thoughtbot-prayers/prayers/thoughtbot-code-review", export: "skill"
  pray "prayfile/thoughtbot-css", path: "../thoughtbot-prayers/prayers/thoughtbot-css", export: "skill"
  pray "prayfile/thoughtbot-data", path: "../thoughtbot-prayers/prayers/thoughtbot-data", export: "skill"
  pray "prayfile/thoughtbot-email", path: "../thoughtbot-prayers/prayers/thoughtbot-email", export: "skill"
  pray "prayfile/thoughtbot-erb", path: "../thoughtbot-prayers/prayers/thoughtbot-erb", export: "skill"
  pray "prayfile/thoughtbot-general", path: "../thoughtbot-prayers/prayers/thoughtbot-general", export: "skill"
  pray "prayfile/thoughtbot-git", path: "../thoughtbot-prayers/prayers/thoughtbot-git", export: "skill"
  pray "prayfile/thoughtbot-graphql", path: "../thoughtbot-prayers/prayers/thoughtbot-graphql", export: "skill"
  pray "prayfile/thoughtbot-html", path: "../thoughtbot-prayers/prayers/thoughtbot-html", export: "skill"
  pray "prayfile/thoughtbot-ios", path: "../thoughtbot-prayers/prayers/thoughtbot-ios", export: "skill"
  pray "prayfile/thoughtbot-javascript-typescript", path: "../thoughtbot-prayers/prayers/thoughtbot-javascript-typescript", export: "skill"
  pray "prayfile/thoughtbot-object-oriented-design", path: "../thoughtbot-prayers/prayers/thoughtbot-object-oriented-design", export: "skill"
  pray "prayfile/thoughtbot-open-source", path: "../thoughtbot-prayers/prayers/thoughtbot-open-source", export: "skill"
  pray "prayfile/thoughtbot-postgres", path: "../thoughtbot-prayers/prayers/thoughtbot-postgres", export: "skill"
  pray "prayfile/thoughtbot-product-review", path: "../thoughtbot-prayers/prayers/thoughtbot-product-review", export: "skill"
  pray "prayfile/thoughtbot-production", path: "../thoughtbot-prayers/prayers/thoughtbot-production", export: "skill"
  pray "prayfile/thoughtbot-python", path: "../thoughtbot-prayers/prayers/thoughtbot-python", export: "skill"
  pray "prayfile/thoughtbot-rails", path: "../thoughtbot-prayers/prayers/thoughtbot-rails", export: "skill"
  pray "prayfile/thoughtbot-react", path: "../thoughtbot-prayers/prayers/thoughtbot-react", export: "skill"
  pray "prayfile/thoughtbot-react-native", path: "../thoughtbot-prayers/prayers/thoughtbot-react-native", export: "skill"
  pray "prayfile/thoughtbot-relational-databases", path: "../thoughtbot-prayers/prayers/thoughtbot-relational-databases", export: "skill"
  pray "prayfile/thoughtbot-ruby", path: "../thoughtbot-prayers/prayers/thoughtbot-ruby", export: "skill"
  pray "prayfile/thoughtbot-sass", path: "../thoughtbot-prayers/prayers/thoughtbot-sass", export: "skill"
  pray "prayfile/thoughtbot-security", path: "../thoughtbot-prayers/prayers/thoughtbot-security", export: "skill"
  pray "prayfile/thoughtbot-shell", path: "../thoughtbot-prayers/prayers/thoughtbot-shell", export: "skill"
  pray "prayfile/thoughtbot-software-processes", path: "../thoughtbot-prayers/prayers/thoughtbot-software-processes", export: "skill"
  pray "prayfile/thoughtbot-swift", path: "../thoughtbot-prayers/prayers/thoughtbot-swift", export: "skill"
  pray "prayfile/thoughtbot-tech-stack", path: "../thoughtbot-prayers/prayers/thoughtbot-tech-stack", export: "skill"
  pray "prayfile/thoughtbot-testing-jest", path: "../thoughtbot-prayers/prayers/thoughtbot-testing-jest", export: "skill"
  pray "prayfile/thoughtbot-testing-rspec", path: "../thoughtbot-prayers/prayers/thoughtbot-testing-rspec", export: "skill"
  pray "prayfile/thoughtbot-web", path: "../thoughtbot-prayers/prayers/thoughtbot-web", export: "skill"
  pray "prayfile/thoughtbot-web-performance", path: "../thoughtbot-prayers/prayers/thoughtbot-web-performance", export: "skill"
end
```

Then:

```sh
pray install
pray verify
```

## Package catalog

- `prayfile/thoughtbot-accessibility` - thoughtbot accessibility guide as pray fragment and skill
- `prayfile/thoughtbot-android` - thoughtbot android guide as pray fragment and skill
- `prayfile/thoughtbot-bash` - thoughtbot bash guide as pray fragment and skill
- `prayfile/thoughtbot-code-review` - thoughtbot code-review guide as pray fragment and skill
- `prayfile/thoughtbot-css` - thoughtbot css guide as pray fragment and skill
- `prayfile/thoughtbot-data` - thoughtbot data guide as pray fragment and skill
- `prayfile/thoughtbot-email` - thoughtbot email guide as pray fragment and skill
- `prayfile/thoughtbot-erb` - thoughtbot erb guide as pray fragment and skill
- `prayfile/thoughtbot-general` - thoughtbot general guide as pray fragment and skill
- `prayfile/thoughtbot-git` - thoughtbot git guide as pray fragment and skill
- `prayfile/thoughtbot-graphql` - thoughtbot graphql guide as pray fragment and skill
- `prayfile/thoughtbot-html` - thoughtbot html guide as pray fragment and skill
- `prayfile/thoughtbot-ios` - thoughtbot ios guide as pray fragment and skill
- `prayfile/thoughtbot-javascript-typescript` - thoughtbot javascript-typescript guide as pray fragment and skill
- `prayfile/thoughtbot-object-oriented-design` - thoughtbot object-oriented-design guide as pray fragment and skill
- `prayfile/thoughtbot-open-source` - thoughtbot open-source guide as pray fragment and skill
- `prayfile/thoughtbot-postgres` - thoughtbot postgres guide as pray fragment and skill
- `prayfile/thoughtbot-principles` - High-level thoughtbot guide principles
- `prayfile/thoughtbot-product-review` - thoughtbot product-review guide as pray fragment and skill
- `prayfile/thoughtbot-production` - thoughtbot production guide as pray fragment and skill
- `prayfile/thoughtbot-python` - thoughtbot python guide as pray fragment and skill
- `prayfile/thoughtbot-rails` - thoughtbot rails guide as pray fragment and skill
- `prayfile/thoughtbot-react` - thoughtbot react guide as pray fragment and skill
- `prayfile/thoughtbot-react-native` - thoughtbot react-native guide as pray fragment and skill
- `prayfile/thoughtbot-relational-databases` - thoughtbot relational-databases guide as pray fragment and skill
- `prayfile/thoughtbot-ruby` - thoughtbot ruby guide as pray fragment and skill
- `prayfile/thoughtbot-sass` - thoughtbot sass guide as pray fragment and skill
- `prayfile/thoughtbot-security` - thoughtbot security guide as pray fragment and skill
- `prayfile/thoughtbot-shell` - thoughtbot shell guide as pray fragment and skill
- `prayfile/thoughtbot-software-processes` - thoughtbot software processes guide as pray fragment and skill
- `prayfile/thoughtbot-swift` - thoughtbot swift guide as pray fragment and skill
- `prayfile/thoughtbot-tech-stack` - thoughtbot tech-stack guide as pray fragment and skill
- `prayfile/thoughtbot-testing-jest` - thoughtbot testing-jest guide as pray fragment and skill
- `prayfile/thoughtbot-testing-rspec` - thoughtbot testing-rspec guide as pray fragment and skill
- `prayfile/thoughtbot-web` - thoughtbot web guide as pray fragment and skill
- `prayfile/thoughtbot-web-performance` - thoughtbot web-performance guide as pray fragment and skill

## Develop this repository

```sh
pray install
pray verify
pray package
```

Source prayers live under `prayers/<name>/`. Git install reads that path source. This repository does not publish a `prayers/v1/` catalog yet.
