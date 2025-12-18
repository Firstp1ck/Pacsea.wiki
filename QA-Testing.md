## QA Testing Setup Instructions

### Prerequisites

Before starting, ensure you have:

1. **Arch Linux or Arch-based distribution** (EndeavourOS, Manjaro, CachyOS, Artix)
2. **System tools:**
   - `pacman` (package manager)
   - `paru` or `yay` (AUR helper) — at least one required for AUR testing
   - `sudo` access (for password prompt tests)
3. **Terminal emulator** (at least one of: `alacritty`, `kitty`, `ghostty`, `xterm`, `gnome-terminal`, `konsole`, `xfce4-terminal`, `tilix`, `mate-terminal`)
4. **Rust toolchain** (stable)

### Important Notes

- Always use `--dry-run` during initial testing to avoid system changes
- Test in a VM or isolated environment when possible
- For password-related tests, ensure you have sudo access configured
- Check the PR description or release notes for specific features being tested
- Report bugs with detailed logs and steps to reproduce

### Step-by-Step Setup

#### Step 1: Install Rust toolchain

```bash
sudo pacman -S rustup
rustup default stable
```

Verify installation:
```bash
rustc --version
cargo --version
```

#### Step 2: Install build dependencies

```bash
sudo pacman -S --needed base-devel git
```

#### Step 3: Clone the repository

```bash
git clone https://github.com/Firstp1ck/Pacsea.git
cd Pacsea
```

#### Step 4: Check out the branch or version to test

If you need to test a specific branch:
```bash
git fetch origin
git checkout <branch-name>
```

To test the latest main branch:
```bash
git checkout main
git pull origin main
```

To test a specific release tag:
```bash
git fetch origin --tags
git checkout <tag-name>
```

Verify you're on the correct branch/tag:
```bash
git branch --show-current
# or for tags:
git describe --tags
```

#### Step 5: Verify AUR helper availability

Check if you have an AUR helper installed:
```bash
which paru || which yay
```

If neither is found, install one (required for AUR testing):
```bash
# For paru:
git clone https://aur.archlinux.org/paru.git
cd paru && makepkg -si && cd ..

# OR for yay:
git clone https://aur.archlinux.org/yay.git
cd yay && makepkg -si && cd ..
```

#### Step 6: Build the project

```bash
cargo build --release
```

This may take several minutes on first build. Subsequent builds will be faster.

#### Step 7: Verify the build

Run a quick check to ensure everything compiles:
```bash
cargo check
```

#### Step 8: Run tests (optional, but recommended)

Before testing manually, verify the test suite passes:
```bash
cargo test -- --test-threads=1
```

**Note:** Some tests are marked as ignored (e.g., password validation tests). To run those:
```bash
cargo test -- --ignored --test-threads=1
```

#### Step 9: Run the application

**Recommended for initial testing (dry-run mode):**
```bash
cargo run -- --dry-run
```

**For actual testing (will execute commands):**
```bash
cargo run --release
```

Or use the built binary directly:
```bash
./target/release/pacsea
```

**With debug logging (useful for troubleshooting):**
```bash
RUST_LOG=pacsea=debug cargo run -- --dry-run
```

Or with verbose flag:
```bash
cargo run -- --dry-run --verbose
```

### Testing Environment Recommendations

1. Use a VM or test system to avoid affecting your main system
2. Start with `--dry-run` to verify behavior without making changes
3. Use a test user with sudo access for password prompt tests
4. Ensure network connectivity for package operations

### Quick Verification Checklist

Before starting QA testing, verify:

- [ ] Rust toolchain installed (`rustc --version` works)
- [ ] Repository cloned and on the correct branch/tag
- [ ] Project builds successfully (`cargo build --release` completes)
- [ ] Tests pass (`cargo test -- --test-threads=1` passes)
- [ ] `pacman` is available (`which pacman`)
- [ ] AUR helper is available (`which paru` or `which yay`)
- [ ] Terminal emulator is installed (at least one from the list)
- [ ] Sudo access works (`sudo -v` succeeds)

### Testing Reference

If available, use the testing checklist at:
```
dev/PR/TESTING_CHECKLIST.md
```

Common testing areas include:
- Package installation/removal flows
- Preflight modal workflows
- Password prompt behavior
- Security scan flows
- System update flows
- Error handling
- Edge cases

For specific feature testing, check for PR documentation files in `dev/PR/` directory.

### Troubleshooting

**Build fails:**
- Ensure Rust stable is installed: `rustup default stable`
- Update Rust: `rustup update stable`
- Clean and rebuild: `cargo clean && cargo build --release`

**Tests fail:**
- Run with single thread: `cargo test -- --test-threads=1`
- Some tests require specific system state; check test output for details

**Application won't start:**
- Check terminal emulator availability
- Verify `pacman` is in PATH
- Run with debug logging: `RUST_LOG=pacsea=debug cargo run`

**AUR operations don't work:**
- Verify `paru` or `yay` is installed and in PATH
- Test AUR helper directly: `paru -S --help` or `yay -S --help`

### Next Steps

1. Review any available PR documentation in `dev/PR/` for feature details
2. Review `dev/PR/TESTING_CHECKLIST.md` for test scenarios (if available)
3. Start with dry-run mode: `cargo run -- --dry-run`
4. Follow the testing checklist systematically
5. Report issues with logs: `RUST_LOG=pacsea=debug cargo run -- --dry-run > test.log 2>&1`

You're ready to start QA testing.