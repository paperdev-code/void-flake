# :milky_way: Void Flake

An empty flake.

## Usage

```nix
{
  inputs.nixpkgs = "github:paperdev-code/void-flake";
}
```

```sh
nix repl
nix-repl> :lf .
nix-repl> inputs.nixpkgs # error: input is void
```
