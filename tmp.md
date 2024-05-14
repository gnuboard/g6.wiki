/api/v1/board/group/{gr_id}
=> /api/v1/groups/{gr_id}/boards
/api/v1/boards 게시판목록
/api/v1/boards/{bo_table} 게시판 1건
/api/v1/boards/{bo_table}/writes => 게시판에 있는 게시글
/api/v1/boards/{bo_table}/writes/{wr_id} => 게시글 1건
/api/v1/boards/{bo_table}/writes/delete => 게시글 일괄 삭제
/api/v1/boards/{bo_table}/{sw} => 게시글 복사or이동(Enum)
/api/v1/boards/{bo_table}/writes/{wr_id}/files/{bf_no} => 파일 다운로드 (GET)
/api/v1/boards/{bo_table}/writes/{wr_id}/comments/{co_id} => 댓글 관련 api

/api/v1/boards-new => 최신글 조회
/api/v1/boards-new/delete => 최신글 삭제

/api/v1/boards/{bo_table}/writes/{wr_id}/{type} => 좋아요 싫어요 (Enum)

맨 뒤 슬래시(/) 삭제
+ 자동저장