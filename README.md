# VULP (Validator Url:Login:Password)

Fast Rust library for validating url:login:password strings using SmallVector, memchr, url, vc

# Installation

Add the library to your `Cargo.toml`:
```toml
[dependencies]
vulp = { git = "https://github.com/NULLSHADExXxNdz213/VULP-NULLSHADE" }
```

### **Usage Example**
```rust

use vulp::{LocalConfig, VULP};

fn main() -> std::io::Result<()> {
    let mut new_validator = VULP::new(&LocalConfig::default());
    let line = b"android://ojqioehtwpefnweuetwerwe@==example.com:gnweugbwekfnwe:ifaentqiewwer";
    assert!(match new_validator.validate(line)) {
        Ok(_) => true,
        e => {
            println!("{:?}", e)
        }
    }
    Ok(())
}
```

## Features
1) Minimal memory allocations
2) High performance

## TODO
Rewrite URL validation from scratch

## License
This library is distributed under the MIT license.

## Author & Contact
- **NULLSHADExXxNdz213** - Author and developer
- **Discord**: https://discord.gg/WYnTDJqG
- **🔥 C_O_M_B_O_S [live]**: https://t.me/+jDKb8DmGYbFkYTQ1
- **🛠️ T_O_O_L_S [secure]**: https://t.me/+jY0A36dJQRYzMzI1
- **🌍 P_R_O_X_I_E_S [hourly]**: https://t.me/+3elhtCx6PM0xMWNl
- **💬 C_H_A_T - G_R_O_U_P [open]**: https://t.me/+DJqE26Q_WrZmOGQ1
- **📞 Contact**: @NULLSHADExXx