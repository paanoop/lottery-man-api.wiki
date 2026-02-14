```
CREATE TABLE mobile_app_releases (
    id INT AUTO_INCREMENT PRIMARY KEY,

    platform ENUM('android', 'ios') NOT NULL DEFAULT 'android',

    version VARCHAR(20) NOT NULL,
    build_number INT NOT NULL,

    release_type ENUM('production', 'staging', 'testing') 
        NOT NULL DEFAULT 'production',

    test_release_date DATETIME NULL,
    publish_date DATETIME NULL,
    release_date DATETIME NULL,

    is_force_update BOOLEAN NOT NULL DEFAULT FALSE,
    is_active BOOLEAN NOT NULL DEFAULT TRUE,

    release_notes TEXT NULL,

    created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at DATETIME NULL ON UPDATE CURRENT_TIMESTAMP,

    UNIQUE KEY uq_platform_version_build (platform, version, build_number)
);

```


