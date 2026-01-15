# Metadata System (MongoDB)

## Vì sao dùng MongoDB
- Schema linh hoạt
- Append-only workload
- Scale ngang (sharding)
- Replica cho HA

---

## Collections

### enterprise
- _id
- name
- retention_days
- plan

### user
- _id
- enterprise_id
- role

### camera
- _id
- enterprise_id
- location
- rtsp_url
- status

### media_node
- _id
- hostname
- status
- last_heartbeat

### video_segment
- _id
- enterprise_id
- camera_id
- start_time
- end_time
- bucket
- object_key
- size

---

## Sharding
Shard key:
- enterprise_id
- start_time

---

## Index bắt buộc
- (enterprise_id, camera_id, start_time, end_time)

---

## Retention
- TTL index theo retention_days
