## 경험치 테이블
```sql
DROP TABLE IF EXISTS tb_xp_history;

CREATE TABLE tb_xp_history (
    record_id BIGINT AUTO_INCREMENT,
    create_date TIMESTAMP(6),
    created_by VARCHAR(255),
    update_by VARCHAR(255),
    update_date TIMESTAMP(6),
    description VARCHAR(255),
    title VARCHAR(255),
    user_id VARCHAR(255),
    xp_point BIGINT NOT NULL,
    PRIMARY KEY (record_id)
);

CREATE INDEX idx_user_id ON tb_xp_history(user_id);
CREATE INDEX idx_title ON tb_xp_history(title);
```

## 이모지 테이블
```sql
DROP TABLE IF EXISTS tb_emoji;

CREATE TABLE tb_emoji ( 
emoji_id VARCHAR(255) PRIMARY KEY, 
status VARCHAR(255), 
user_id VARCHAR(255), 
target_type VARCHAR(255), 
target_id VARCHAR(255),
create_date TIMESTAMP(6),
created_by VARCHAR(255),
update_by VARCHAR(255),
update_date TIMESTAMP(6)
);