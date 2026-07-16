# Bài 4: Chiến Lược Sinh Dữ Liệu Giả Lập & Test Case

## 1. Mega-Prompt duy nhất đã sử dụng

```text
Vai trò:
Bạn là Senior QA Automation Engineer và Senior Java Developer, có kinh nghiệm thiết kế test data, kiểm thử bảo mật đăng nhập và viết Unit Test bằng JUnit 5.

Mục tiêu:
Chỉ trong một lần trả lời, hãy thực hiện đồng thời hai nhiệm vụ:
1. Sinh một bộ Mock Data định dạng JSON gồm đúng 5 user, tương ứng với 5 kịch bản kiểm thử đăng nhập.
2. Sinh mã nguồn JUnit 5 bằng Java để đọc bộ dữ liệu JSON đó và kiểm thử phương thức:
   login(String username, String password)

Ngữ cảnh:
Hệ thống TechShop có class UserAuthentication với phương thức login(String username, String password). Hiện chưa có Database test nên dữ liệu phải được giả lập trực tiếp bằng JSON. Tôi không cung cấp source code thật của phương thức login, vì vậy bạn được phép xây dựng các giả định tối thiểu dựa trên tên phương thức và các kịch bản kiểm thử.

Các giả định nghiệp vụ bắt buộc:
- login() trả về true khi username và password chính xác, tài khoản tồn tại và không bị khóa.
- login() trả về false khi mật khẩu sai.
- login() trả về false khi tài khoản bị khóa.
- login() trả về false khi username hoặc password chứa chuỗi có dấu hiệu SQL Injection.
- login() trả về false khi password rỗng.
- Không kết nối Database thật.
- Có thể dùng một repository giả lập hoặc mock repository trong Unit Test.
- Không ghi log hoặc hiển thị mật khẩu thật.

Bộ dữ liệu JSON phải có đúng 5 phần tử, đại diện cho:
1. Thông tin đăng nhập đúng.
2. Sai mật khẩu.
3. Tài khoản bị khóa.
4. Username chứa mã độc SQL Injection.
5. Mật khẩu rỗng.

Mỗi phần tử JSON phải có các trường:
- testCaseId
- description
- username
- password
- storedPassword
- locked
- expectedResult

Yêu cầu đối với dữ liệu:
- Dữ liệu phải rõ ràng, không trùng lặp testCaseId.
- expectedResult phải là boolean.
- Kịch bản SQL Injection phải sử dụng một chuỗi kiểm thử an toàn, chỉ phục vụ mục đích test, ví dụ: admin' OR '1'='1.
- Không sử dụng thông tin đăng nhập thật.
- JSON phải hợp lệ và có thể được Jackson đọc thành List<LoginTestData>.

Yêu cầu đối với mã JUnit 5:
- Sử dụng Java 17.
- Sử dụng JUnit 5.
- Sử dụng Jackson ObjectMapper để đọc file JSON.
- Dùng @ParameterizedTest và @MethodSource để chạy toàn bộ 5 test case.
- Tạo class DTO LoginTestData ánh xạ đúng các trường JSON.
- Giả định file JSON được đặt tại:
  src/test/resources/login-test-data.json
- Không kết nối Database thật.
- Dùng một repository giả lập nội bộ hoặc Mockito để mô phỏng việc tìm user.
- Trong mã test, xây dựng tối thiểu một phiên bản giả định của UserAuthentication hoặc mock dependency cần thiết để các test case có thể hiểu và chạy độc lập.
- Không thay đổi dữ liệu test trong quá trình chạy.
- Phải assert kết quả thực tế với expectedResult.
- Thông báo lỗi assert phải chứa testCaseId và description.
- Mã phải bao phủ đủ 5 kịch bản.
- Không tạo thêm kịch bản thứ 6.
- Không sử dụng JUnit 4.
- Không viết mã giả; phải cung cấp code Java hoàn chỉnh, có import đầy đủ.

Quy tắc kiểm tra SQL Injection trong phiên bản giả định:
- Nếu username hoặc password chứa một trong các dấu hiệu như:
  "' OR '1'='1", "--", hoặc ";"
  thì login() phải trả về false.

Định dạng đầu ra bắt buộc:
Chỉ trả về đúng hai phần theo thứ tự:

Phần 1: "Mock Data JSON"
- Đặt toàn bộ JSON trong một code block json.

Phần 2: "JUnit 5 Test Code"
- Đặt toàn bộ mã Java trong một code block java.
- Không giải thích ngoài hai phần này.
```

## 2. Mock Data JSON do AI sinh ra

File đề xuất: `src/test/resources/login-test-data.json`

```json
[
  {
    "testCaseId": "TC_LOGIN_001",
    "description": "Đăng nhập thành công khi username và password chính xác",
    "username": "valid.user",
    "password": "Valid@123",
    "storedPassword": "Valid@123",
    "locked": false,
    "expectedResult": true
  },
  {
    "testCaseId": "TC_LOGIN_002",
    "description": "Đăng nhập thất bại khi mật khẩu không chính xác",
    "username": "wrong.password.user",
    "password": "Wrong@123",
    "storedPassword": "Correct@123",
    "locked": false,
    "expectedResult": false
  },
  {
    "testCaseId": "TC_LOGIN_003",
    "description": "Đăng nhập thất bại khi tài khoản đã bị khóa",
    "username": "locked.user",
    "password": "Locked@123",
    "storedPassword": "Locked@123",
    "locked": true,
    "expectedResult": false
  },
  {
    "testCaseId": "TC_LOGIN_004",
    "description": "Đăng nhập thất bại khi username chứa chuỗi SQL Injection",
    "username": "admin' OR '1'='1",
    "password": "AnyPassword@123",
    "storedPassword": "AnyPassword@123",
    "locked": false,
    "expectedResult": false
  },
  {
    "testCaseId": "TC_LOGIN_005",
    "description": "Đăng nhập thất bại khi mật khẩu rỗng",
    "username": "empty.password.user",
    "password": "",
    "storedPassword": "NotEmpty@123",
    "locked": false,
    "expectedResult": false
  }
]
```

## 3. Mã nguồn JUnit 5 do AI sinh ra

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.TestInstance;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.Arguments;
import org.junit.jupiter.params.provider.MethodSource;

import java.io.IOException;
import java.io.InputStream;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.stream.Stream;

import static org.junit.jupiter.api.Assertions.assertEquals;

@TestInstance(TestInstance.Lifecycle.PER_CLASS)
class UserAuthenticationTest {

    private static final String TEST_DATA_FILE = "/login-test-data.json";

    private final ObjectMapper objectMapper = new ObjectMapper();

    @DisplayName("Kiểm thử phương thức login bằng dữ liệu JSON")
    @ParameterizedTest(name = "{0} - {1}")
    @MethodSource("provideLoginTestData")
    void login_shouldReturnExpectedResult(
            String testCaseId,
            String description,
            LoginTestData testData) {

        InMemoryUserRepository userRepository = new InMemoryUserRepository();

        /*
         * Chỉ thêm user hợp lệ vào repository khi username không chứa
         * dấu hiệu SQL Injection. Điều này mô phỏng dữ liệu người dùng
         * được lưu trong hệ thống mà không cần Database thật.
         */
        if (!containsSqlInjectionPattern(testData.getUsername())) {
            userRepository.save(new UserAccount(
                    testData.getUsername(),
                    testData.getStoredPassword(),
                    testData.isLocked()
            ));
        }

        UserAuthentication userAuthentication =
                new UserAuthentication(userRepository);

        boolean actualResult = userAuthentication.login(
                testData.getUsername(),
                testData.getPassword()
        );

        assertEquals(
                testData.isExpectedResult(),
                actualResult,
                () -> "Test thất bại: "
                        + testCaseId
                        + " - "
                        + description
        );
    }

    Stream<Arguments> provideLoginTestData() throws IOException {
        List<LoginTestData> testDataList = loadTestData();

        if (testDataList.size() != 5) {
            throw new IllegalStateException(
                    "File JSON phải chứa đúng 5 test case, nhưng thực tế có: "
                            + testDataList.size()
            );
        }

        return testDataList.stream()
                .map(testData -> Arguments.of(
                        testData.getTestCaseId(),
                        testData.getDescription(),
                        testData
                ));
    }

    private List<LoginTestData> loadTestData() throws IOException {
        try (InputStream inputStream =
                     getClass().getResourceAsStream(TEST_DATA_FILE)) {

            if (inputStream == null) {
                throw new IllegalStateException(
                        "Không tìm thấy file test data: "
                                + TEST_DATA_FILE
                );
            }

            return objectMapper.readValue(
                    inputStream,
                    new TypeReference<List<LoginTestData>>() {
                    }
            );
        }
    }

    private boolean containsSqlInjectionPattern(String value) {
        if (value == null) {
            return false;
        }

        String normalizedValue = value.toLowerCase();

        return normalizedValue.contains("' or '1'='1")
                || normalizedValue.contains("--")
                || normalizedValue.contains(";");
    }

    /**
     * Phiên bản giả định tối thiểu của class UserAuthentication.
     *
     * <p>Do đề bài không cung cấp source code thật của phương thức login,
     * class này mô phỏng các Business Rule cần thiết để chạy Unit Test.</p>
     */
    static class UserAuthentication {

        private final UserRepository userRepository;

        UserAuthentication(UserRepository userRepository) {
            this.userRepository = userRepository;
        }

        boolean login(String username, String password) {
            if (username == null
                    || password == null
                    || password.isBlank()) {
                return false;
            }

            if (containsInjectionPattern(username)
                    || containsInjectionPattern(password)) {
                return false;
            }

            Optional<UserAccount> userAccountOptional =
                    userRepository.findByUsername(username);

            if (userAccountOptional.isEmpty()) {
                return false;
            }

            UserAccount userAccount = userAccountOptional.get();

            if (userAccount.isLocked()) {
                return false;
            }

            return userAccount.getPassword().equals(password);
        }

        private boolean containsInjectionPattern(String value) {
            String normalizedValue = value.toLowerCase();

            return normalizedValue.contains("' or '1'='1")
                    || normalizedValue.contains("--")
                    || normalizedValue.contains(";");
        }
    }

    interface UserRepository {

        Optional<UserAccount> findByUsername(String username);
    }

    static class InMemoryUserRepository implements UserRepository {

        private final Map<String, UserAccount> users = new HashMap<>();

        void save(UserAccount userAccount) {
            users.put(userAccount.getUsername(), userAccount);
        }

        @Override
        public Optional<UserAccount> findByUsername(String username) {
            return Optional.ofNullable(users.get(username));
        }
    }

    static class UserAccount {

        private final String username;
        private final String password;
        private final boolean locked;

        UserAccount(
                String username,
                String password,
                boolean locked) {
            this.username = username;
            this.password = password;
            this.locked = locked;
        }

        String getUsername() {
            return username;
        }

        String getPassword() {
            return password;
        }

        boolean isLocked() {
            return locked;
        }
    }

    static class LoginTestData {

        private String testCaseId;
        private String description;
        private String username;
        private String password;
        private String storedPassword;
        private boolean locked;
        private boolean expectedResult;

        public LoginTestData() {
        }

        public String getTestCaseId() {
            return testCaseId;
        }

        public void setTestCaseId(String testCaseId) {
            this.testCaseId = testCaseId;
        }

        public String getDescription() {
            return description;
        }

        public void setDescription(String description) {
            this.description = description;
        }

        public String getUsername() {
            return username;
        }

        public void setUsername(String username) {
            this.username = username;
        }

        public String getPassword() {
            return password;
        }

        public void setPassword(String password) {
            this.password = password;
        }

        public String getStoredPassword() {
            return storedPassword;
        }

        public void setStoredPassword(String storedPassword) {
            this.storedPassword = storedPassword;
        }

        public boolean isLocked() {
            return locked;
        }

        public void setLocked(boolean locked) {
            this.locked = locked;
        }

        public boolean isExpectedResult() {
            return expectedResult;
        }

        public void setExpectedResult(boolean expectedResult) {
            this.expectedResult = expectedResult;
        }
    }
}
```

## 4. Kết luận

- Mega-Prompt đã yêu cầu AI thực hiện đồng thời việc sinh Mock Data và mã nguồn Unit Test trong một lần trả lời.

- Bộ dữ liệu JSON có đúng 5 user tương ứng với 5 kịch bản bắt buộc.

- Mã kiểm thử sử dụng Java 17, JUnit 5, Jackson, `@ParameterizedTest` và `@MethodSource`.

- Test không cần Database thật mà sử dụng repository lưu dữ liệu trong bộ nhớ.

- Do source code thật của `login()` không được cung cấp, bài làm sử dụng một phiên bản giả định tối thiểu dựa trên các Business Rule trong đề bài.
