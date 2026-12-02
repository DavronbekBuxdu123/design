# PPE model
Place a licensed, validated YOLO ONNX model at `ppe.onnx`. Input float32 NCHW [1,3,640,640], RGB normalized 0–1, stretched image; output [1,6,N] in 640px coordinates (cx,cy,w,h,helmet score,no_helmet score). Class order helmet, no_helmet. Model is not included. Demo works without model. Validate accuracy before any real use.
