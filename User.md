module: core

Model : 
```ts
const schema = new mongoose.Schema({
    sid: { type: Number, },
    org: { type: mongoose.Schema.Types.ObjectId, ref: 'organizations', },
    manager: { type: mongoose.Schema.Types.ObjectId, ref: 'users', },
    groups: [{ type: mongoose.Schema.Types.ObjectId, ref: 'categories' }],
    calzzes: [{ type: mongoose.Schema.Types.ObjectId, ref: 'clazzes', }],
    desig: { type: String, trim: true, },
    dept: { type: String, trim: true, },
    isStudent: { type: Boolean, default: false, }, // student users
    isStaff: { type: Boolean, default: false, }, // Staff users
    isActive: { type: Boolean, default: true, },
    isAdmin: { type: Boolean, default: false },
    isSupport: { type: Boolean, default: false },
    isSuper: { type: Boolean, default: false },
    isSales: { type: Boolean, default: false },
    name: { type: String, trim: true, },
    desc: { type: String, trim: true, },
    email: { type: String, trim: true, },
    phone: { type: String, trim: true, },
    address: { type: String, trim: true, },
    permanentAddress: { type: String, trim: true, },
    photo: { type: String, trim: true, },
    rollNo: { type: String, trim: true, },
    regNo: { type: String, trim: true, },
    acYear: { type: String, trim: true, },
    extId: { type: String, trim: true, },
    empId: { type: String, trim: true, },
    pan: { type: String, trim: true, },
    dl: { type: String, trim: true, },// Driving licence
    aadhar: { type: String, trim: true, },
    uan: { type: String, trim: true, }, // PF uniq Account number
    pf: { type: String, trim: true, }, // PF account number
    dob: { type: Date, }, // date of Birth
    doj: { type: Date, }, // Date of join
    doe: { type: Date, }, // Date of exit
    doa: { type: Date, }, // Date of marraige aniversary
    note: { type: String, trim: true, },
    resume: { type: String, trim: true, }, // file
    fatherName: { type: String, trim: true, },
    fatherDob: { type: Date },
    fatherPhone: { type: String, trim: true, },
    motherName: { type: String, trim: true, },
    motherPhone: { type: String, trim: true, },
    motherDob: { type: Date },
    gaurdianName: { type: String, trim: true, },
    gaurdianPhone: { type: String, trim: true, },
    spouseName: { type: String, trim: true, },
    spousePhone: { type: String, trim: true, },
    spouseDob: { type: Date },
    bankDetails: { type: String, trim: true, },
    familyDetails: { type: String, trim: true, },
    employmentDetails: { type: String, trim: true, },
    experienceDetails: { type: String, trim: true, },
    educationDetails: { type: String, trim: true, },
    extra: {},  // Additional fields
}, { timestamps: true });

```
API:

```ts
router.get("/api/users", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, UserCtrl.queryAll);
router.get("/api/users/:userId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, UserCtrl.get);
router.post("/api/users", AuthCtrl.checkUserIdToken, userUpload.fields([{ name: 'photo', maxCount: 1 }]), UploadFileCtrl.create, utils.refactorUpload, UserCtrl.create);
router.put("/api/users/bulk", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, UserCtrl.bulkUpdate);
router.delete("/api/users/bulk", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, UserCtrl.bulkRemove);
router.put("/api/users/:userId", AuthCtrl.checkUserIdToken, userUpload.fields([{ name: 'photo', maxCount: 1 }]), UploadFileCtrl.create, utils.refactorUpload, UserCtrl.update);
router.delete("/api/users/:userId", AuthCtrl.checkUserIdToken, upload.none(), utils.refactorUpload, UserCtrl.remove);
```
