module: academic


model:

```ts
const schema = new mongoose.Schema({
    sid: { type: Number, },
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations', },
    clazz: { type: mongoose.Schema.Types.ObjectId, ref: 'clazzes', },
    subject: { type: mongoose.Schema.Types.ObjectId, ref: 'subjects', },
    name: { type: String, trim: true, },
    desc: { type: String, trim: true, },
}, { timestamps: true });

```

apis

```ts
router.get("/api/lessons", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LessonCtrl.queryAll);
router.get("/api/lessons/:lessonId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LessonCtrl.get);
router.put("/api/lessons/bulk", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LessonCtrl.bulkUpdate);
router.delete("/api/lessons/bulk", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LessonCtrl.bulkRemove);
router.post("/api/lessons", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LessonCtrl.create);
router.put("/api/lessons/:lessonId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LessonCtrl.update);
router.delete("/api/lessons/:lessonId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, LessonCtrl.remove);

```